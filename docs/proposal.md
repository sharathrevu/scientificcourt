# ScientificCourt – AI-Based Scientific Claim Verification

## 1. Introduction

ScientificCourt is an AI-based application that helps users check whether a scientific claim is supported by research evidence. The system uses multiple AI agents to examine a claim from different perspectives and provide a final verdict with supporting evidence.

## 2. Problem Statement

Scientific information is widely available online, but it can be difficult to identify whether a claim is scientifically reliable. Reading and comparing research papers takes time. ScientificCourt aims to make this process easier by automatically finding relevant research evidence and analyzing it.

## 3. Objectives

- Allow users to enter a scientific claim.
- Find relevant scientific research and evidence.
- Use AI agents to examine supporting and opposing evidence.
- Generate a final verdict with explanations and references.
- Provide a simple interface for users.

## 4. Proposed System

The user enters a scientific claim through a web application.

1. The system searches for relevant scientific evidence.
2. A Supporting Agent identifies evidence that supports the claim.
3. A Challenging Agent identifies evidence that disagrees with the claim.
4. A Judge Agent reviews both sides and produces a final verdict.
5. The application displays the verdict, explanation, and research references.

Possible verdicts include:
- Supported
- Refuted
- Not enough evidence

The system will also allow users to review the evidence behind the result.

## 5. Technologies

- **Programming language:** Python
- **Frontend:** Streamlit
- **Backend:** FastAPI
- **Database:** SQLite
- **AI model:** An affordable LLM API, to be selected after testing
- **Research dataset:** SciFact
- **Version control:** Git and GitHub

## 6. Team Responsibilities

- **Sharath:** Research dataset and evidence retrieval.
- **Harika:** AI agents and debate process.
- **Ashritha:** User interface, backend, and database.

All team members will participate in integration, testing, and documentation.

## 7. Project Timeline

| Phase | Work |
|---|---|
| Week 1 | Project setup and proposal |
| Week 2 | Dataset preparation and evidence retrieval |
| Week 3 | Supporting and Challenging Agents |
| Week 4 | Judge Agent and final verdict |
| Week 5 | Frontend and backend integration |
| Week 6 | Testing and improvements |
| Week 7 | Final documentation and presentation |

## 8. Testing and Evaluation

We will test the application using scientific claims with known evidence and compare its predictions with the expected results.

We will evaluate:
- Whether the final verdict is correct.
- Whether the references support the explanation.
- Whether the system handles claims with insufficient evidence.
- Whether the application works reliably.

We will also compare the multi-agent approach with a simpler single-agent approach to understand whether using multiple agents improves the results.

## 9. Expected Outcome

The expected outcome is a working web application where users can enter scientific claims and receive a verdict based on research evidence. The application will demonstrate how multiple AI agents can work together to analyze scientific information.
