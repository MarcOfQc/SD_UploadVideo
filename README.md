# System design: Upload video
## System Architecture Diagram
![System design schema for upload a video](./assets/UploadVideoSchema.png "System design Upload video")

### Flow
1. The user request a pre-signed url to be allowed to upload its video
2. The API servers validate that the user is allowed to upload video and send back a pre-signed url to the bucket
3. By using the url, the client upload the original video in a bucket storage
4. The S3 bucket send a New object created event
5. A transcoding servers listens to the event, grab the newly video and transcoding (generate thumbnail, encode in different resolution, encode audio, metadata)
6. The transcoding is done
   1. Move to a bucket for transcoded video
   2. The server publish an event TranscodingCompleted to a queue with the metadata of the video
7. A Completed Transcoding handler listens to the event and insert the information of the video in the Metadata DB

## Technology Stack
### Services will be in the AWS ecosystem
  - S3 bucket for the video storage, original and transcoded
  - Lambda to manage newly uploaded video event from S3, API, handler
  - SQS to queue completion message that will be consumed to the Completed Transcoding handler
  - DynamoDB for the database
  - API Gateway to be combined with the API lambda for security and monitoring/logging
  - Cloudfront for the CDN, that will allow better access to videos
  - CloudWatch to monitor issues
  
  The reason to go with AWS by using the built-in feature that allow communication between different services, for example, s3 event and Lambda, [Overview S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html).
  AWS propose pricing bundle via LightSail

  Lambda would be a good choice over EC2 since we could split the processing of a video in small chunks, instead of having an EC2 that would process heavy video. Also as I mentionned, by default S3 send event to lambdas. Having similar with EC2 will require a SQS that receive S3 events and then EC2 consume the message, which will occur more cost.

### Language will be NodeJs + Typescript

  The reason for the choice is learning curve since if the frontend is in React/React Native, you already know what you need to write in NodeJs. Also, Typescript allow better lisibility with the typing. Librairy for ffmpeg and aws sdk exist for nodejs. Also, with its nature, NodeJs allow parallelism so we could split a video processing.

  By skipping the learning process, we have more time to review the system so it will be ready for the launch. 

## Design Trade-offs & Assumptions
### Trade-offs
- Because of the assumptions, we could go with CDN with all video to have the speed. If we want to save cost, we could CDN only the popular videos.
- I went with real-time processing because we might allow users to publish their videos after processing. It depend also to the user target, if an user of Europe want to have its video available to North America as soon as possible, we might not want the batch processing that will only process on a specific time.
  
### Assumptions
- 20k-50k DAU -> ~1% are content creators = 200-500 daily creators (assume 350 DC)
- Assume a video on average is 300MB per day per creator
- 350 Videos * 300MB = 105GB per day -> ~3.15TB per month


## Operational/Infrastructure Notes

### API specifications

```yaml
openapi: 3.0.3
info:
  title: Video Upload API
  version: 1.0.0

paths:
  /api/videos/upload-url:
    post:
      summary: Get a pre-signed upload URL
      description: >
        Creates a temporary pre-signed URL that allows an authenticated user
        to upload a video directly to storage.
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateUploadUrlRequest"
      responses:
        "200":
          description: Pre-signed upload URL created successfully
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/CreateUploadUrlResponse"
        "400":
          description: Invalid file information
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
        "401":
          description: Missing or invalid bearer token
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
        "403":
          description: User is not allowed to upload videos
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"

  /api/videos/{metadataId}:
    get:
      summary: Get video processing information
      description: >
        Returns metadata and processing status for a video owned by the
        authenticated user.
      security:
        - bearerAuth: []
      parameters:
        - name: metadataId
          in: path
          required: true
          description: Video metadata ID returned when creating the upload URL.
          schema:
            type: string
            example: vid_01HRX7K2M8V9Y4T3
      responses:
        "200":
          description: Video processing information returned successfully
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/VideoProcessingInfo"
        "401":
          description: Missing or invalid bearer token
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
        "403":
          description: User does not have access to this video
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
        "404":
          description: Video was not found
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    CreateUploadUrlRequest:
      type: object
      required:
        - fileName
        - contentType
        - fileSizeBytes
      properties:
        fileName:
          type: string
          example: my-video.mp4
        contentType:
          type: string
          example: video/mp4
        fileSizeBytes:
          type: integer
          format: int64
          example: 524288000

    CreateUploadUrlResponse:
      type: object
      required:
        - metadataId
        - uploadUrl
        - expiresAt
        - ttlSeconds
      properties:
        metadataId:
          type: string
          example: vid_01HRX7K2M8V9Y4T3
        uploadUrl:
          type: string
          format: uri
          example: https://storage.example.com/uploads/my-video.mp4?signature=abc123
        expiresAt:
          type: string
          format: date-time
          example: "2026-05-03T18:45:00Z"
        ttlSeconds:
          type: integer
          example: 900

    VideoProcessingInfo:
      type: object
      required:
        - metadataId
        - name
        - status
        - thumbnailUrl
        - createdAt
        - updatedAt
      properties:
        metadataId:
          type: string
          example: vid_01HRX7K2M8V9Y4T3
        name:
          type: string
          example: my-video.mp4
        status:
          $ref: "#/components/schemas/VideoProcessingStatus"
        thumbnailUrl:
          type: string
          format: uri
          nullable: true
          example: https://cdn.example.com/thumbnails/vid_01HRX7K2M8V9Y4T3.jpg
        createdAt:
          type: string
          format: date-time
          example: "2026-05-03T18:30:00Z"
        updatedAt:
          type: string
          format: date-time
          example: "2026-05-03T18:36:00Z"

    VideoProcessingStatus:
      type: string
      enum:
        - waiting_upload
        - uploaded
        - queued
        - transcoding
        - completed
        - failed
      example: transcoding

    ErrorResponse:
      type: object
      required:
        - error
        - message
      properties:
        error:
          type: string
          example: unauthorized
        message:
          type: string
          example: Missing or invalid bearer token.
```

### Fault-tolerance and retry strategies
- Uploading video: User can retry its video, if still fails, request admin help
- Transcoding: Retry and log error
- Metadata DB: With multi region replica, we could redirect the traffic for the time being. Or have a backup database that will then become the new main database
- Completed transcoded handler: Return the message to the queue so it can be processed again

## AI usage
Thread on chatGPT: https://chatgpt.com/share/69f87d93-0058-83ea-a7ab-723ce5f4e15b