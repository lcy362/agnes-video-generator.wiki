# Text to Video API: Free AI Video Generation API

Integrate free AI video generation into your applications with the Agnes API. Developer-friendly, zero cost, production-ready.

> 📖 **Official page:** [Text to Video API: Free AI Video Generation API](https://video.lichuanyang.top/en/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/api-docs

## Introduction

The Agnes API provides programmatic access to AI video generation capabilities. Whether you're building a content creation platform, automating video production, or integrating AI video into your existing workflow, the API offers a straightforward way to generate videos from text, images, and scripts. Best of all, it's completely free — no hidden costs, no credit card required, no high-end GPU needed.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/v1/videos` | Create a new video generation task. Submit your prompt, configuration, and preferences. |
| GET | `/v1/videos/{task_id}` | Poll the status and result of a video generation task. Returns progress information. |
| GET | `/v1/models` | List available AI video models and their capabilities, resolutions, and parameters. |

## API Features

**Multiple Generation Modes**

Text-to-video, image-to-video, and keyframe-based generation. Choose the mode that fits your use case.

**Configurable Parameters**

Control resolution, duration, seed values, negative prompts, and video chaining modes for precise output.

**Async Task Processing**

Submit tasks and poll for results asynchronously. Perfect for batch processing and integration into automated workflows.

**WebSocket Progress**

Real-time progress updates via WebSocket for building interactive user experiences.

**Free Tier Included**

All API features are available on the free tier. No rate limiting for non-commercial use. No GPU needed — get started without any financial or hardware commitment.

**Standard Integration**

Standard REST API with JSON request/response format. Compatible with any programming language and framework.

## Quick Start Example

```bash
# Install the client
pip install agnes-api

# Generate a video
from agnes import AgnesClient

client = AgnesClient(api_key="your-key")
task = client.create_video(
    prompt="A serene mountain lake at sunrise",
    width=1152,
    height=768,
    num_frames=121
)
print(f"Task created: {task.id}")

# Poll until complete
result = client.wait_for_completion(task.id)
print(f"Video URL: {result.video_url}")
```

## Conclusion

The Agnes API makes AI video generation accessible to every developer. With a straightforward REST interface, comprehensive documentation, and a genuine free tier with no hidden costs, it's the easiest way to add video generation capabilities to your applications. No credit card required — just an API key and your creativity.

## Official Resources

- Official page: https://video.lichuanyang.top/en/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
