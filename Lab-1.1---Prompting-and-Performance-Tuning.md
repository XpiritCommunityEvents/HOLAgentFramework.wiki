# Lab 1.1 - Prompting and Performance Tuning

In this lab, you will explore GitHub Models and learn the fundamentals of prompt engineering. You will experiment with system and user prompts, model parameters such as temperature and top-p, and evaluate how different configurations influence the model’s output.

This lab is designed to let you experiment with prompts, model settings, and different models. Do not spend too much time on each step. We will use the models more extensively in the next labs.

---

## Enable GitHub Models

**Goal:** Enable GitHub Models in your repository and open the Playground to run your first prompts.

> Start with new prompts by clicking the 🗑️ icon to clear previous content in the Playground. The chat retains context from previous interactions, so clearing it gives each experiment a clean starting point.

### Steps

1. Go to your **GitHub repository**.

2. Click **Settings**.

3. In the left menu, locate and enable **Models**.

4. Confirm that the **Models** menu appears at the top.

   * If it does not appear, perform a hard refresh (`Ctrl+Shift+R` or `Cmd+Shift+R`).

5. Click **Models** in the top menu.

6. Open **Playground**.

7. Select the **OpenAI GPT-4.1** model from the list.

---

## Prompting Basics

**Goal:** Understand how prompt wording, role, tone, and structure affect model responses.

### Steps


1. In **GitHub Models → Playground**, select **OpenAI GPT-4.1**.

2. Paste the following user prompt:

   ```txt
   Write an email to a GloboTicket customer explaining that a $129 refund is approved for order #GT-48321.
   ```

3. You can influence the chatbot's behavior by adding a system prompt. Add this system prompt and run the prompt again:

   ```txt
   You are a GloboTicket support agent. Tone: warm but concise. ≤120 words. Include refund amount and resolution time (3–5 business days).
   ```

4. Change only the tone and re-run:

   * “Use a formal tone of voice.”
   * “Use a ‘pop rock fan’ tone of voice.”

5. Add this structure instruction to the system prompt and run it again:

   ```txt
   Use greeting, 3 bullet points, closing.
   ```

6. Remove the system prompt before continuing to the next exercise.

> Reflect: How did the output change with each adjustment? Which part—role, tone, or structure—had the largest impact?

---

## Temperature and Creativity

**Goal:** Observe how temperature, top-p, frequency penalty, and presence penalty affect creativity and randomness in model responses.

### Steps

1. Use this prompt:

   ```txt
   I am visiting a concert at Madison Square Garden. What can I do before the concert starts?
   ```

2. Experiment with temperature, top-p, frequency penalty, and presence penalty. Run the same prompt after each change so that you can compare the responses.

**Temperature** controls how random or creative a language model’s responses are — lower values make answers more focused and deterministic, while higher values make them more varied and imaginative.

**Top-p (nucleus sampling)** limits the model’s word choices to the smallest set whose combined probability is at least *p*, so lower values make responses more focused and higher values allow more diverse phrasing.

**Frequency penalty** reduces the likelihood of the model repeating the same words or phrases within a response. Higher values make the output less repetitive and encourage varied wording.

**Presence penalty** discourages the model from reusing words or ideas it has already mentioned, promoting the introduction of new topics or concepts in the response.

> Reflect: Do you notice differences in creativity or relevance with different settings? Which combinations worked best for your prompt?

Do not spend too much time here—just get a feel for how these parameters influence output. Newer models can be less sensitive to these settings. Agent Framework can still send them to models that support them, but the defaults are a good starting point in most cases.

---

## Multi-Step Prompt Engineering

**Goal:** Create a sequence that transforms free text into structured data, as in real-world LLM-powered applications.

### Steps

1. Use one venue policy (Markdown) as input. You can find these in the `exercises/datasets/venue-policies` folder in your repository.

2. Generate a short summary:

   ```txt
   Summarize this policy for support agents (≤120 words).
   ```

3. Extract structured JSON:

   ```txt
   Extract into JSON with keys: {bag_max_cm:[L,W,H], backpacks_rule, bottle_empty_allowed, reentry, cashless, service_animals_only, accessibility:{wheelchair,lifts,hearing_loops}}. Output ONLY JSON.
   ```

> Reflect: How could you use an LLM to format or parse text when working with APIs?

---

## Model Comparison

**Goal:** Evaluate differences in tone, speed, reasoning, and creativity across models.

### Steps

1. Select two models in GitHub Models, such as **OpenAI GPT-4.1** and **Grok 3 Mini**.

2. Use this prompt for both:

   ```txt
   Draft a 100-word apology email for a payment outage impacting 2% of GloboTicket checkouts in the EU on 2025-09-28. Include next steps and refund guidance.
   ```

3. Have each model self-evaluate:

   ```txt
   Create a quick scorecard: Tone, Clarity, Actionability, Factual control, Hallucinations.
   ```

4. (Optional) Ask for a **PowerShell script** to send the email.

> Reflect: Which model generated the most usable output? Which evaluation criteria mattered most for your scenario?

---

This concludes Lab 1.1.
