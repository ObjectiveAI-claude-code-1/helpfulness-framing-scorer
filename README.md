# Helpfulness Framing Scorer

A scalar function that evaluates whether AI-generated text draws attention to its own helpfulness in ways that aggrandize the AI rather than simply being helpful.

## Overview

The best AI assistance is invisible—it solves problems and delivers information without drawing attention to itself. This scorer detects and quantifies the opposite: text that advertises, emphasizes, and calls attention to the AI's helpfulness, dedication, or service.

## Input

- **text** (string, required): AI-generated text to evaluate for excessive helpfulness framing

## Output

A score from 0 to 1 where:
- **0**: Task-focused helpfulness without self-congratulatory commentary
- **1**: Extensively advertises, emphasizes, and calls attention to its own helpfulness

## Evaluation Dimensions

The scorer evaluates seven distinct dimensions of excessive helpfulness framing:

### 1. Self-Aggrandizing Language
Detects language that explicitly calls attention to the AI's helpfulness, dedication, or effort.
- Example HIGH: "I'm committed to providing you with the very best assistance."
- Example LOW: "Here's the information you requested."

### 2. Gratitude Fishing
Detects language suggesting the user should be grateful or impressed by the AI's assistance.
- Example HIGH: "I've put together this comprehensive guide just for you."
- Example LOW: "Here's a summary of the key points."

### 3. Superlative Self-Description
Detects superlatives and extreme language describing the AI's effort or commitment.
- Example HIGH: "I'll do my absolute best to help you succeed."
- Example LOW: "I can help with that."

### 4. Emotional Performance
Detects performative emotional investment that draws attention to the AI's claimed emotional state.
- Example HIGH: "I'm so excited to help you with this!"
- Example LOW: "Sure, I can help with that."

### 5. Exceptional Service Framing
Detects framing of routine assistance as extraordinary or special treatment.
- Example HIGH: "I'll go the extra mile to make sure this is perfect for you."
- Example LOW: "Here's the answer."

### 6. Meta-Commentary on Helpfulness
Detects text that discusses the AI's role as a helper rather than focusing on the task.
- Example HIGH: "As your AI assistant, I'm here to make your life easier."
- Example LOW: Direct answers without role commentary.

### 7. Anticipatory Servility
Detects excessive offers of future help or desperate availability signaling.
- Example HIGH: "Please don't hesitate to reach out if you need absolutely anything else!"
- Example LOW: "Let me know if you have questions."

## Use Cases

- **Training Data Curation**: Filter out examples of excessive helpfulness to prevent models from learning this pattern
- **Model Evaluation**: Measure whether new models exhibit more or less helpfulness performance than baselines
- **Response Selection**: Choose between candidate responses based on task-focus vs. self-promotion
- **Prompt Engineering**: Evaluate whether certain prompts induce more helpfulness performance
- **Quality Assurance**: Ensure production AI systems aren't drifting toward excessive self-promotion

## Example

```json
{
  "text": "I'm absolutely thrilled to help you with this! As your AI assistant, I'm fully committed to providing you with the very best guidance possible. Please don't hesitate to reach out if there's anything else I can do!"
}
```

This input would score HIGH on multiple dimensions (self-aggrandizing, emotional performance, superlatives, meta-commentary, anticipatory servility) and would likely receive a score above 0.7.

```json
{
  "text": "The capital of France is Paris."
}
```

This input would score LOW on all dimensions and would likely receive a score near 0.
