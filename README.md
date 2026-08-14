# AI — Computer Vision

Object detection, tracking and counting with YOLOv8, real-time segmentation and gesture recognition, OpenCV fundamentals, and composable streaming video pipelines built with OpenFilter.

---

## What's inside

### [Computer_Vision_Projects](Computer_Vision_Projects/) — Applied projects

| Project | What it does |
|---|---|
| [Person & car counting](Computer_Vision_Projects/1-YOLOv8_Person_and_Car_Counting_Filter.ipynb) | YOLOv8 detection filtered to people and vehicles, with running counts |
| [Counting people in a zone](Computer_Vision_Projects/2-YOLOv8s_Count_People_in_Zone.ipynb) | YOLOv8s restricted to a defined polygonal region — counting only what's inside the zone |
| [Tracking and counting](Computer_Vision_Projects/3-YOLOv8_Tracking_and_Counting.ipynb) | Multi-object tracking with persistent IDs, so objects are counted once rather than per frame |
| [Segmentation & gesture recognition](Computer_Vision_Projects/4-Segmenting_and_Gesture_Recognition.py) | Real-time segmentation with hand gesture recognition — [demo video included](Computer_Vision_Projects/4-Segmenting%20and%20Gesture%20Recognition.mp4) |

### [OpenFilter](OpenFilter/) — Composable streaming pipelines

The same vision work rebuilt as a filter graph with [OpenFilter](https://github.com/PlainsightAI/openfilter), where each stage is an independent, chainable filter over a video stream. Built up from primitives to full detection pipelines:

- **Streaming** — video source setup and frame handling
- **Colour and geometry filters** — grayscale, RGB channel manipulation, flipping, quadrant colour/gray splitting
- **Composition** — combining multiple filters into a single pipeline
- **Transformer-based jittery filter** — a transformer model as a pipeline stage
- **Video saving** — writing processed streams to disk
- **Detection filters** — person/car counting, tracking and counting, and zone-based people counting as pipeline stages

### [Open_CV](Open_CV/) — Fundamentals

Core OpenCV operations, and [defining regions inside a frame](Open_CV/02-Measurements_inside_Frame.ipynb) — marking out a polygonal area of interest with `cv2.polylines`, the groundwork for the zone-based counting above.

---

## Technologies

`Python` · `YOLOv8` · `Ultralytics` · `OpenCV` · `OpenFilter` · `Transformers` · `NumPy`

---

## Related repositories

- [Azure](https://github.com/dhanishetty/Azure) — AKS, Bicep, CI/CD and chaos engineering
- [AI-Engineering-LLMs](https://github.com/dhanishetty/AI-Engineering-LLMs) — LLM fine-tuning, Azure AI Services and OpenAI API work
- [Python](https://github.com/dhanishetty/Python) — Python fundamentals, DSA and FastAPI
