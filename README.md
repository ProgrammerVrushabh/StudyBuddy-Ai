# StudyBuddy AI 🎓

An AI-powered personalized learning platform with an integrated chatbot tutor, built for the **Lenovo/Bharat AI Capstone Project** under **SDG 4: Quality Education**.

**Live Demo:** [Chat with StudyBuddy AI](https://cdn.botpress.cloud/webchat/v5.0/shareable.html?configUrl=https://files.bpcontent.cloud/2026/08/29/11/20260829115951-B8IT2K8P.json)

---

## Problem Statement

Students often lack access to structured, personalized learning paths and have no reliable way to get their academic doubts resolved outside fixed class hours. This is especially common in rural schools, tier-2/tier-3 cities, and among self-study learners without access to private tutoring — leading to widening learning gaps, lower confidence, and poorer academic outcomes.

## Solution

StudyBuddy AI gives every student free, on-demand access to a personal tutor that adapts to their level and pace:

- **AI Chatbot Tutor** — answers subject doubts with step-by-step explanations instead of just giving final answers
- **Personalized Learning Dashboard** — recommends topics based on the student's level and performance
- **Quick Quiz** — tests understanding and automatically flags weak topics
- **Resource Recommendation Engine** — suggests notes, videos, and practice sets targeted at weak areas
- **Progress Tracker** — logs topics covered and quiz scores over time to visualize improvement

## How It Works

1. Student opens the chatbot and selects their subject and grade/level.
2. The AI tutor (grounded in a curated knowledge base) answers doubts step-by-step and checks understanding before moving on.
3. A quick quiz assesses the student's grasp of the subject and flags weak topics.
4. Based on weak topics, the bot recommends targeted resources.
5. Progress (topics covered, quiz scores) is tracked across sessions.

## Tech Stack

| Component | Technology |
|---|---|
| Chatbot Platform | [Botpress](https://botpress.com/) |
| AI / NLP | OpenAI API / Hugging Face Transformers |
| Knowledge Base | Curated subject-topic content (grounds chatbot answers) |
| Interface | Botpress Webchat (embeddable, shareable link) |
| Analytics (planned) | Python (pandas, matplotlib) for progress tracking dashboard |

## Repository Structure

```
studybuddy-ai/
├── README.md                  # This file
├── docs/
│   └── StudyBuddy_AI_Capstone.pdf   # Full capstone submission document
├── knowledge-base/
│   └── topics.csv              # Seed knowledge base entries (subject, topic, explanation, resources)
├── bot-config/
│   └── studybuddy-export.json  # Botpress bot export / flow configuration
└── screenshots/
    ├── welcome.png
    ├── doubt-solving.png
    ├── quiz.png
    └── resource-recommendation.png
```

> Note: Update this structure to match what you actually upload — at minimum include your Botpress export/config and the knowledge base content as proof of source work.

## Features Demonstrated

- ✅ Homepage / welcome interface
- ✅ AI chatbot solving a student doubt step-by-step
- ✅ Quick quiz with automatic scoring
- ✅ Resource recommendation based on weak topics
- ⬜ Progress tracker dashboard (future scope — Python analytics)

See `/screenshots` for proof-of-work captures.

## Future Scope

- Voice input for students with limited typing comfort or literacy
- Multi-language support (Hinglish, regional languages) for wider rural accessibility
- Dedicated mobile application
- Spaced-repetition based revision reminders
- Teacher-facing dashboard showing class-wide weak areas

## SDG Alignment

**SDG 4 — Quality Education:** ensures inclusive and equitable quality education and promotes lifelong learning opportunities for all. StudyBuddy AI directly supports this by giving students — regardless of location or financial background — free, on-demand access to personalized academic support.

## Author

Vrushabh — B.Tech, Computer Science (AI & Data Science)
Lenovo/Bharat AI Capstone Project Submission
