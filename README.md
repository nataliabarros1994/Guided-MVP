# EstiMate MVP

A computer vision application that estimates construction materials from photos using reference objects for scale detection.

## Overview

EstiMate allows users to photograph walls, floors, or any surface alongside a known reference object (credit card or door), and automatically calculates the real-world dimensions. Based on these measurements, the app estimates the quantity of materials needed (paint, tiles, etc.).

## Features

- **Automatic Scale Detection**: Uses OpenCV to detect credit cards or doors in photos and calculate pixels-per-meter ratio
- **Interactive Area Selection**: Draw rectangles on the image to select areas for measurement
- **Real-time Dimension Calculation**: Instantly converts pixel measurements to meters
- **Material Estimation**: Calculates paint (liters) and tiles needed based on area
- **Responsive Design**: Mobile-first UI that works on phones, tablets, and desktops
- **Touch Support**: Full touch interaction for mobile devices

## How It Works

1. **Upload**: Take or upload a photo containing a reference object (credit card or standard door)
2. **Scale Detection**: The backend uses computer vision to detect the reference and calculate the scale
3. **Mark Area**: Draw a rectangle over the surface you want to measure
4. **Get Estimate**: The app calculates real dimensions and estimates materials needed

### Reference Objects

| Object | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Credit Card (ISO/IEC 7810 ID-1) | 85.6mm x 53.98mm | ~1.587 |
| Standard Door | 80cm x 200cm | ~0.4 |

## Tech Stack

### Backend
- **Python 3.12+**
- **FastAPI** - Modern async web framework
- **OpenCV (cv2)** - Computer vision for contour detection
- **NumPy** - Numerical computations
- **Uvicorn** - ASGI server

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **CSS3** - Responsive styling with CSS Grid/Flexbox

## Project Structure

```
EstiMate-MVP/
├── app/                      # Backend (FastAPI)
│   ├── __init__.py
│   ├── main.py              # API endpoints
│   ├── vision.py            # OpenCV scale detection
│   ├── estimator.py         # Material calculations
│   └── schemas.py           # Pydantic models
├── client/                   # Frontend (React)
│   ├── src/
│   │   ├── components/
│   │   │   ├── Upload.jsx   # Photo upload + scale detection
│   │   │   ├── MarkArea.jsx # Interactive area selection
│   │   │   └── ReviewEstimate.jsx # Results display
│   │   ├── App.jsx          # Main component
│   │   ├── main.jsx         # Entry point
│   │   └── styles.css       # Responsive styles
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── scripts/                  # Utility scripts
│   ├── generate_test_images.py
│   └── generate_all_test_images.py
├── uploads/                  # Uploaded images (gitignored)
├── requirements.txt
├── .env.example
└── .gitignore
```

## Prerequisites

- **Python 3.12+** with pip
- **Node.js 18+** with npm
- **Git**

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/EstiMate-MVP.git
cd EstiMate-MVP
```

### 2. Backend Setup

```bash
# Create virtual environment
python3 -m venv .venv

# Activate virtual environment
source .venv/bin/activate  # Linux/macOS
# or
.venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

### 3. Frontend Setup

```bash
cd client
npm install
cd ..
```

### 4. Environment Configuration

```bash
cp .env.example .env
# Edit .env if needed
```

## Running the Application

### Start Backend (Terminal 1)

```bash
source .venv/bin/activate
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend will be available at: `http://127.0.0.1:8000`

### Start Frontend (Terminal 2)

```bash
cd client
npm run dev
```

Frontend will be available at: `http://127.0.0.1:5173`

## API Reference

### `GET /`
Health check endpoint.

**Response:**
```json
{"msg": "EstiMate MVP API running"}
```

### `POST /detect-scale`
Detects reference objects and calculates scale from an uploaded image.

**Request:**
- `file` (multipart/form-data): Image file (JPEG, PNG)
- `reference_type` (optional): `"card"` or `"door"` to force detection type

**Response:**
```json
{
  "reference_type": "card",
  "reference_found": true,
  "pixels_per_meter": 1175.23,
  "image_width": 1920,
  "image_height": 1080,
  "annotated_image_url": "/uploads/filename_annotated.jpg",
  "candidates": [
    {
      "aspect_ratio": 1.58,
      "area": 25000,
      "bbox": [100, 200, 300, 189]
    }
  ]
}
```

### `POST /estimate`
Calculates material estimates based on area.

**Request:**
```json
{
  "mode": "guided",
  "surfaces": [
    {"type": "wall", "area_m2": 12.5}
  ],
  "waste_factor": 0.10,
  "skill_level": "average",
  "tile_size_cm": 30,
  "paint_coverage_m2_per_liter": 10.0
}
```

**Response:**
```json
{
  "paint_liters": 1.38,
  "tiles_needed": 156,
  "total_area_m2": 13.75
}
```

### `POST /upload-image`
Simple image upload (without scale detection).

**Request:**
- `file` (multipart/form-data): Image file

**Response:**
```json
{"message": "file saved", "path": "uploads/filename.jpg"}
```

## Testing

### Generate Test Images

```bash
source .venv/bin/activate

# Generate basic test images
python scripts/generate_test_images.py

# Generate all variations (8 images)
python scripts/generate_all_test_images.py
```

### Test Scale Detection

```bash
# Test with credit card image
curl -X POST -F "file=@test_images/card_standard.png" \
  http://127.0.0.1:8000/detect-scale

# Test with door image
curl -X POST -F "file=@test_images/door_standard.png" \
  -F "reference_type=door" \
  http://127.0.0.1:8000/detect-scale
```

### Run End-to-End Test

```bash
chmod +x test_flow.sh
./test_flow.sh
```

## Configuration

### Environment Variables

Create a `.env` file based on `.env.example`:

```env
# API Configuration
API_HOST=127.0.0.1
API_PORT=8000

# Upload settings
UPLOAD_DIR=uploads
MAX_FILE_SIZE=10485760  # 10MB

# Vision settings
MIN_CONTOUR_AREA=500
CARD_ASPECT_RATIO=1.587
DOOR_ASPECT_RATIO=0.4
ASPECT_TOLERANCE=0.15
```

### Reference Object Calibration

Edit `app/vision.py` to adjust reference sizes:

```python
REFERENCE_SIZES = {
    "card": {"width": 0.0856, "height": 0.05398},  # meters
    "door": {"width": 0.80, "height": 2.00},       # meters
}
```

## Troubleshooting

### Backend Issues

**Error: `ModuleNotFoundError: No module named 'cv2'`**
```bash
pip install opencv-python-headless
```

**Error: `externally-managed-environment`**
```bash
# Delete and recreate venv
rm -rf .venv
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Error: Port 8000 already in use**
```bash
# Find and kill process
lsof -i :8000
kill -9 <PID>
```

### Frontend Issues

**Error: `ENOENT: package.json not found`**
```bash
cd client
npm init -y
npm install react react-dom vite @vitejs/plugin-react
```

**CORS errors in browser**
The backend includes CORS middleware. Ensure you're accessing the frontend at the correct URL (`http://127.0.0.1:5173`).

### Scale Detection Issues

**Reference not detected:**
- Ensure the reference object (card/door) is fully visible
- Good lighting improves detection
- The object should have clear edges
- Try specifying `reference_type` explicitly

**Inaccurate measurements:**
- Hold the camera perpendicular to the surface
- Avoid perspective distortion
- Ensure the reference object is on the same plane as the surface being measured

## Development

### Backend Development

```bash
# Run with auto-reload
uvicorn app.main:app --reload

# Run tests
pytest tests/
```

### Frontend Development

```bash
cd client

# Development server with HMR
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Code Style

- **Python**: Follow PEP 8 guidelines
- **JavaScript**: Use ES6+ features, functional components with hooks

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- OpenCV community for computer vision tools
- FastAPI for the excellent web framework
- React team for the UI library

---

**EstiMate MVP** - Estimate construction materials from photos with computer vision.
