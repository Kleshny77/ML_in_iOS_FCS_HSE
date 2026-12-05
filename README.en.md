# Machine Learning on iOS

[Русский](README.md) · **English**

A collection of projects from the mobile machine learning course at the HSE University Faculty of Computer Science. It includes Core ML apps, a game that demonstrates agent training, and experiments with adaptive interfaces.

## Projects

| Project | What to explore |
|---|---|
| [ArkanoidRL](ArkanoidRL) | SwiftUI game with manual and agent modes. You can watch the agent's actions and see its training progress. |
| [SentimentAnalyzer](homework_2/SentimentAnalyzer) | Text sentiment and toxicity analysis with Core ML. The project includes a share extension and a widget. |
| [LunchClassifier](Доклад/LunchClassifier) | Prototype that recognizes pizza, sushi, and burgers in photos and estimates calories. [Run it and prepare the models](Доклад/LunchClassifier/README.md). |
| [MortgageMLCalculator](hw3/MortgageMLCalculator) | Mortgage calculator with home price prediction from a Core ML model. |
| [AttentionTrainer](hw4/braintrainer-todo) | Attention and memory trainer that adjusts difficulty based on response accuracy and speed. [How difficulty adapts](hw4/braintrainer-todo/AttentionTrainer/README.md). |
| [TradeAI](hw4/TradeAI) | Coursework prototype for analyzing exchange rates, forecasting, and simulating trades. |

## Exercises

- [Seminar1](Seminar1) covers introductory image classification, model export, and Core ML integration.
- [HW2](HW2) is a separate exercise with Reality Composer Pro and RealityKit.
- [Presentation and data](Доклад) contains the LunchClassifier presentation materials and dataset preparation scripts.

Each app has its own Xcode project. Open it from the project directory and select a simulator that meets its deployment target. For example, `ArkanoidRL` targets iOS 18.5 or later and `SentimentAnalyzer` targets iOS 26.0 or later. For `LunchClassifier`, prepare the food classification model separately using the instructions in its README.
