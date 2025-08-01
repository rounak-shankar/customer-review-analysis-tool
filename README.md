# Customer Review Analysis Tool

A full-stack application for analyzing customer reviews using Natural Language Processing (NLP).

## Features

- Upload CSV or Excel files containing customer reviews
- Sentiment analysis (positive, negative, neutral)
- Emotion detection
- Keyword extraction and visualization
- Topic modeling
- Named entity recognition
- Rating vs. sentiment analysis
- Export results as PDF or Excel

## Tech Stack

### Frontend
- Next.js with App Router
- TypeScript
- Tailwind CSS
- shadcn/ui components
- Recharts for data visualization

### Backend
- FastAPI (Python)
- NLTK and spaCy for NLP
- Pandas for data processing
- ReportLab for PDF generation
- XlsxWriter for Excel generation

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.11+
- Docker and Docker Compose (optional)

### Running with Docker Compose

The easiest way to run the application is using Docker Compose:

\`\`\`bash
docker-compose up
\`\`\`

This will start both the frontend and backend services.

### Manual Setup

#### Backend

1. Navigate to the backend directory:
\`\`\`bash
cd backend
\`\`\`

2. Create a virtual environment:
\`\`\`bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
\`\`\`

3. Install dependencies:
\`\`\`bash
pip install -r requirements.txt
\`\`\`

4. Download required NLTK and spaCy resources:
\`\`\`bash
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('vader_lexicon')"
\`\`\`

5. Start the backend server:
\`\`\`bash
uvicorn app:app --reload
\`\`\`

#### Frontend

1. Install dependencies:
\`\`\`bash
npm install
\`\`\`

2. Start the development server:
\`\`\`bash
npm run dev
\`\`\`

## Usage

1. Open your browser and navigate to http://localhost:3000
2. Sign in or create an account
3. Upload a CSV or Excel file containing customer reviews
4. View the analysis results on the dashboard
5. Export the results as PDF or Excel

## Project Structure

\`\`\`
├── app/                  # Next.js frontend
│   ├── api/              # API routes
│   ├── dashboard/        # Dashboard pages
│   ├── login/            # Authentication pages
│   ├── upload/           # File upload page
│   └── ...
├── components/           # React components
│   ├── dashboard/        # Dashboard-specific components
│   ├── ui/               # UI components
│   └── ...
├── lib/                  # Utility functions
│   ├── api.ts            # API client
│   ├── auth.ts           # Authentication utilities
│   ├── database.ts       # Database utilities
│   └── ...
├── backend/              # Python backend
│   ├── app.py            # FastAPI application
│   ├── requirements.txt  # Python dependencies
│   └── ...
└── ...
\`\`\`

## License

This project is licensed under the MIT License - see the LICENSE file for details.
