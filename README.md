# Task-3
FOSSIEE Internship Task 3

# Research Plan: Evaluating Open-Source AI Models for Student Competence Analysis

## Approach to Model Selection and Evaluation
To address the challenge of analyzing Python code written by students and producing useful prompts for assessing their understanding, I explored **open-source large language models (LLMs)** available on **Hugging Face**. These models are capable of handling both natural language and code effectively.

For the initial prototype, I chose **GPT-Neo 1.3B by EleutherAI** as the main candidate. It is open-source, well-recognized in the research community, and flexible enough to transform code inputs into meaningful natural language outputs.

---

## Evaluation Strategy
The plan is to design a prototype where the model accepts a student’s Python snippet as input and generates **insightful prompts** such as:

- *“How does this function contribute to the overall program?”*  
- *“What is the significance of the loop condition used here?”*  
- *“Does this solution handle all possible edge cases?”*

To validate its usefulness, I will run experiments with both **correct** and **faulty** student-written Python programs. The generated prompts will then be **manually assessed** based on their **relevance, depth, and ability to encourage conceptual reasoning** without directly revealing the solution.

---

## Reasoning (Required)

### What makes a model suitable for high-level competence analysis?
- Strong Python code comprehension and error-pattern awareness (loops, mutability, scoping, recursion, I/O).  
- Reliable instruction following and steerability (adherence to “no solutions,” style constraints, and length caps).  
- Ability to articulate conceptual frames (naming the underlying idea, not just pointing to a line).  
- Multi-turn dialogue quality and calibration (expressing uncertainty, asking focused follow-ups).  
- Practicality: permissive license, runs locally, manageable context length and latency.  

---

### How would you test whether a model generates meaningful prompts?
- **Rubric-based human ratings** on specificity, conceptual depth, diagnostic value, and actionability.  
- **Automatic “solution-leak” checks** (detect long code blocks, patch-like outputs, or near-identical solutions via similarity).  
- **Behavioral efficacy**: after reading the prompts, do students identify or fix the issue more often, and can they explain the concept correctly?  
- **Generality check**: prompts remain helpful across varied problems and do not rely on revealing final code.  

---

### What trade-offs might exist between accuracy, interpretability, and cost?
- Larger code models improve accuracy but raise latency/cost; smaller models are cheaper but may miss subtle misconceptions.  
- A two-stage pipeline (static/StarCoder2 for code signals + Mistral for pedagogy) boosts interpretability and control at slight complexity cost.  
- Highly constrained prompts improve safety (no solutions) but may reduce completeness unless balanced with clear, actionable hints.  

---

### Why did you choose the model you evaluated, and what are its strengths or limitations?
- **Chosen**: Mistral 7B Instruct for prompt generation — Apache 2.0 license, good instruction-following, strong general reasoning, runs on a single GPU.  
- **Strengths**: controllability, multi-turn quality, clear prose for Socratic prompts.  
- **Limitations**: not code-specialized; may miss nuanced Python semantics or occasionally drift into code suggestions — mitigated via strict prompt constraints, stop-sequences, and (optionally) StarCoder2-7B or AST-derived cues for precision.  
