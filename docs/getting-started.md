# Getting Started

## Prerequisites

- Python 3.11+
- Node.js 18+
- OpenAI API key
- Google Cloud credentials (for Slides export)

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/ZhaoxuanJenniferZhang/mkdocs-pitch-generation.git
cd mkdocs-pitch-generation
```

### 2. Install Dependencies

```bash
# Backend
cd backend
pip install -r requirements.txt

# Frontend
cd ../frontend
npm install
```

### 3. Configure Environment

Create a `.env` file:

```env
OPENAI_API_KEY=sk-xxxxx
GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json
```

### 4. Run the Application

```bash
# Start backend
cd backend
uvicorn main:app --reload

# Start frontend (new terminal)
cd frontend
npm run dev
```

Access the application at `http://localhost:3000`

## Usage Guide

### Creating Your First Pitch

1. **Click "New Pitch"** on the dashboard
2. **Enter your requirements**:
   - Topic: "Q4 Sales Performance Review"
   - Audience: "Executive Team"
   - Tone: "Professional"
   - Slides: 8-10
3. **Add key points** (optional):
   - Revenue growth: 15% YoY
   - New customers: 50+
   - Top performing regions
4. **Click "Generate"**

### Customizing Generated Content

- **Edit text**: Click any text block to modify
- **Reorder slides**: Drag and drop in the sidebar
- **Change theme**: Select from theme gallery
- **Regenerate slide**: Click refresh icon on individual slides

### Exporting

Supported formats:
- PowerPoint (.pptx)
- PDF
- Google Slides (requires Google account)

## API Reference

### Generate Pitch

```bash
POST /api/pitch/generate
Content-Type: application/json

{
  "topic": "Q4 Sales Review",
  "audience": "executives",
  "tone": "professional",
  "slide_count": 10,
  "key_points": ["revenue growth", "new customers"]
}
```

### Response

```json
{
  "pitch_id": "abc123",
  "slides": [
    {
      "title": "Q4 Sales Performance",
      "content": ["15% YoY growth", "50+ new customers"],
      "layout": "title_slide"
    }
  ],
  "status": "generated"
}
```

## Troubleshooting

**Q: Generation is slow**
A: First generation may take 30-60 seconds. Subsequent generations are faster.

**Q: Export fails**
A: Check your Google Cloud credentials are valid and have Slides API enabled.

**Q: Content quality is poor**
A: Provide more specific key points and requirements for better results.
