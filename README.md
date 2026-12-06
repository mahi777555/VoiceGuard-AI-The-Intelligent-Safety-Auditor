# VoiceGuard-AI-The-Intelligent-Safety-Auditor
VoiceGuard AI is an intelligent safety auditing system that analyzes AI voice-agent conversations, detects policy violations, identifies risky responses, and generates safety alerts to improve the security and reliability of AI interactions.
## Overview

VoiceGuard AI is an automated safety auditing system designed to analyze AI voice-agent conversations and identify potentially unsafe responses. It detects policy violations such as sharing confidential information, making false promises, misrepresenting fees, requesting sensitive information, abusive language, and threats.

The system evaluates conversations, assigns risk levels, generates incidents, and suggests safer alternative responses to improve the safety and reliability of AI voice agents.

## Problem Statement

AI voice agents handle large volumes of customer conversations, but they may sometimes provide incorrect information, make false promises, reveal confidential details, or violate company policies. These issues can create security risks and reduce customer trust. VoiceGuard AI aims to automatically monitor conversations, detect policy violations, verify safety rules, and generate alerts. The system is designed with the goal of supporting 100,000 calls per day.

## Key Features

- **Conversation Analysis:** Analyze transcripts in TXT, CSV, and JSON formats.
- **Policy Violation Detection:** Identify unsafe responses using predefined safety rules.
- **Risk Classification:** Categorize conversations as Safe, Suspicious, or Critical.
- **Incident Management:** Record and track detected violations.
- **Custom Policy Management:** Add and manage custom safety policies.
- **Benchmark Evaluation:** Evaluate detection performance using different test datasets.
- **Automated Testing:** Verify safety invariants through built-in tests.
- **Counterfactual Suggestions:** Provide safer alternative responses.
- **Performance Testing:** Test the system using a synthetic dataset of 100,000 calls.
- **Dashboard:** View analysis results, incidents, history, and performance metrics.

## Technologies Used

- HTML
- CSS
- JavaScript
- Regular Expressions (Regex)
- Browser Local Storage

## System Workflow

1. Upload or provide a conversation transcript.
2. Extract conversation turns and identify speakers.
3. Analyze agent responses using predefined safety policies.
4. Detect policy violations and calculate risk scores.
5. Classify the conversation based on its risk level.
6. Generate incidents and suggest safer alternatives.
7. Display the results through the dashboard.

## Project Structure

```text
VoiceGuard-AI/
│
├── index.html
└── README.md
```

## How to Run

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project folder.
3. Open `index.html` in Google Chrome or any modern web browser.
4. Navigate through the dashboard.
5. Upload a transcript and start analyzing conversations.
6. Explore the Policies, Incidents, History, Benchmark, and Tests sections.

No additional installation is required.

## Testing and Performance

The current prototype includes:

- 12 built-in automated invariant tests, all passing.
- Policy detection and transcript analysis tests.
- Benchmark evaluation using sample, adversarial, and held-out cases.
- A synthetic performance test involving 100,000 calls.

The local synthetic benchmark achieved approximately 392,412 calls per second in the test environment. This result is experimental and does not represent production performance or concurrent processing capacity.

## Current Limitations

- The current detection engine mainly uses predefined regular-expression rules.
- Actual audio recording and speech-to-text transcription are not implemented.
- Data is stored locally using browser Local Storage.
- A trained AI/ML model and centralized backend are not yet integrated.

## Future Enhancements

- Integrate speech-to-text technology for audio transcription.
- Implement NLP and machine-learning models for contextual analysis.
- Develop a Python backend using FastAPI.
- Integrate a centralized database for incident management.
- Improve multilingual and cross-turn violation detection.
- Support real-time conversation monitoring.
- Improve scalability for large-scale deployment.

## Expected Outcome

VoiceGuard AI aims to provide a reliable and scalable safety auditing solution that automatically identifies risky AI voice-agent responses, detects policy violations, and helps maintain secure and trustworthy customer interactions.

## Project Domain

Artificial Intelligence | AI Safety | Voice Agents | Software Engineering
