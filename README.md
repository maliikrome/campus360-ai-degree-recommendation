# campus360-ai-degree-recommendation
AI-powered degree recommendation system for Campus 360 ERP
# Campus 360 AI Degree Recommendation System

An intelligent academic counselor that helps students discover bachelor's degree programs.
Helps prospective students choose a degree. It considers:
- Intermediate background
- Subject-wise marks
- Interests (optional)
- Career goals (optional)
- Current trends

## Features
- 🎯 5-Step wizard
- 📊 Adaptive AI scoring
- 📈 Ranked matches with percentages
- 📝 Detailed explanations
- 🎨 Modern UI

## Quick Start

### Backend
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_ai_data
python manage.py runserver
