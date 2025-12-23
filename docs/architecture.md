# Architecture

## System Overview

```
┌────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │  Input   │  │  Slide   │  │  Theme   │  │  Export  │       │
│  │  Form    │  │  Editor  │  │  Gallery │  │  Panel   │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│                      Backend (FastAPI)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Pitch       │  │  Content     │  │  Export      │         │
│  │  Controller  │  │  Generator   │  │  Service     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
       ┌──────────┐    ┌──────────┐    ┌──────────┐
       │  OpenAI  │    │  Theme   │    │  Google  │
       │  GPT-4   │    │  Store   │    │  Slides  │
       └──────────┘    └──────────┘    └──────────┘
```

## Components

### Frontend (React + TypeScript)

#### Input Form
- Multi-step wizard for pitch requirements
- Real-time validation
- Audience persona selection

#### Slide Editor
- WYSIWYG editing with live preview
- Drag-and-drop slide reordering
- Markdown support for content

#### Theme Gallery
- Pre-built professional themes
- Custom color picker
- Font selection

#### Export Panel
- Format selection (PPTX, PDF, Google Slides)
- Quality settings
- Download progress tracking

### Backend (FastAPI + Python)

#### Pitch Controller
```python
@app.post("/api/pitch/generate")
async def generate_pitch(request: PitchRequest):
    # 1. Validate input
    validated = validate_request(request)

    # 2. Generate content
    content = await content_generator.generate(validated)

    # 3. Apply theme
    styled = theme_engine.apply(content, request.theme)

    # 4. Store and return
    pitch_id = await store.save(styled)
    return {"pitch_id": pitch_id, "slides": styled}
```

#### Content Generator
- Uses GPT-4 for intelligent content creation
- Structured output parsing for slide format
- Context-aware bullet point generation

#### Export Service
- PowerPoint generation using python-pptx
- PDF rendering via WeasyPrint
- Google Slides API integration

### Data Models

```python
class PitchRequest(BaseModel):
    topic: str
    audience: str
    tone: Literal["formal", "casual", "persuasive"]
    slide_count: int = 10
    key_points: List[str] = []
    theme_id: Optional[str] = None

class Slide(BaseModel):
    title: str
    content: List[str]
    layout: str
    notes: Optional[str] = None

class Pitch(BaseModel):
    id: str
    slides: List[Slide]
    theme: Theme
    created_at: datetime
    status: str
```

## AI Pipeline

### 1. Requirement Analysis
```
User Input → NLP Parser → Structured Requirements
```

### 2. Outline Generation
```
Requirements → GPT-4 → Slide Outline with Titles
```

### 3. Content Expansion
```
Outline → GPT-4 (per slide) → Detailed Content
```

### 4. Theme Application
```
Content + Theme → Renderer → Styled Slides
```

## Security Considerations

- API key rotation and secure storage
- Rate limiting per user/session
- Content filtering for inappropriate material
- User data encryption at rest

## Performance Optimizations

- Parallel slide generation for faster results
- Theme caching for repeated use
- Async export processing
- CDN for static theme assets
