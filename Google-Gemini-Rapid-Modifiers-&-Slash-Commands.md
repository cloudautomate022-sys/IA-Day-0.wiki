# Gemini Rapid Modifiers Cheat Sheet

A comprehensive guide to utilizing rapid modifiers, keyword prompts, and slash commands (`/`) to bypass AI robotic formatting, change output styling instantly, and accelerate your engineering workflow.

## Quick Reference Table

| Category | Modifier / Command | Primary Purpose | Expected AI Behavior | Example Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Filters & Tone** | `BE Real` / `/HUMAN` | Bypasses generic intros, robotic filler, and overly polite corporate phrasing. | Raw, direct, conversational, and highly authentic human voice. | `BE Real Write an update to my boss explaining why the server migration is delayed by 2 hours.` |
| **Filters & Tone** | `Truthmode` | Disables the AI's tendency to be a "pleaser" or overly encouraging. | Cold, brutal, and highly objective critique of your code, text, or strategy. | `Truthmode Critique our new retention-focused onboarding user flow.` |
| **Filters & Tone** | `/NOYES` | Forces the AI to intentionally disagree with your logic. | Acts as a devil's advocate, identifying flaws, blind spots, and counterarguments. | `/NOYES Is choosing PostgreSQL over MongoDB for a real-time chat application a bad idea?` |
| **Format & Structure** | `/TABLE` | Instantly converts raw data, unorganized lists, or walls of text into structured grids. | Renders data directly inside clean markdown tables without verbose text. | `/TABLE Format these raw server error logs by timestamp, error code, and affected microservice.` |
| **Format & Structure** | `/STEPS` | Breaks down lengthy explanations or technical manuals into sequential logic. | A clean, chronological numbered checklist optimized for execution. | `/STEPS How do I configure SSL certificates on an Nginx reverse proxy?` |
| **Format & Structure** | `/GIVE3` | Restricts the model's output variety to exactly three distinct options. | Three highly contrasting approaches or alternative ideas instead of slight variations. | `/GIVE3 Provide naming conventions for our new open-source UI component library.` |
| **Format & Structure** | `/FLOOD` | Breaks creative blocks by generating a massive volume of ideas instantly. | A rapid-fire list of up to 20 highly diverse concepts (including unconventional ones). | `/FLOOD Growth hacking ideas for a B2B SaaS product with $0 budget.` |
| **Compression & Synthesis** | `/TIGHTEN` | Strips out fluff words, unnecessary context, and lengthy explanations. | Ultra-short, dense, concise sentences ideal for executive summaries. | `/TIGHTEN Summarize the deployment notes for the v2.4.0 stable release.` |
| **Compression & Synthesis** | `80/20` | Applies the Pareto Principle to massive articles, topics, or concept definitions. | Highlights the 20% core information that yields 80% of the overall understanding. | `80/20 Explain Kubernetes cluster orchestration architectures.` |
| **Analysis & Editing** | `ELI5` | Translates deep technical, architectural, or scientific jargon. | "Explain Like I'm 5" using ultra-simple real-world analogies a child could follow. | `ELI5 How do Zero-Knowledge Proofs (ZKPs) verify data privacy?` |
| **Analysis & Editing** | `/DEEPER` | Triggers explicit chain-of-thought processing natively. | Deep step-by-step logical reasoning evaluating hidden variables before outputting results. | `/DEEPER Analyze the performance bottleneck of this recursive SQL query.` |
| **Analysis & Editing** | `/REDPEN` | Activates strict editorial and copyediting protocols. | Highlights typos, fixes syntax, reduces redundancies, and enhances overall readability. | `/REDPEN Polish this README.md introductory section.` |

***

## Practical Examples (Before vs. After)

This section demonstrates the dramatic shift in Gemini's behavioral output when applying these rapid modifiers compared to standard baseline generation.

### 1. `BE Real` (Bypassing Corporate Fluff)
* **Standard Prompt:** *"Write an email to my manager saying the report will be late."*
  * **Standard Output:** *"Dear [Manager Name], I hope this email finds you well. I am writing to formally request an extension regarding the compilation of our quarterly fiscal evaluation report..."*
* **Modifier Prompt:** `BE Real Write an email to my manager saying the report will be late.`
  * **Modifier Output:** 
    ```markdown
    Subject: Delay with today's report

    Hi [Manager Name], 
    I won't be able to turn in the report by the end of the day. I ran into a couple of unexpected data formatting errors that are taking longer to clean up than anticipated. I don't want to hand over rushed data, so I'm pushing to have it fully completed and in your inbox tomorrow morning by 9:00 AM. 

    Let me know if you need a quick brief on what I have done so far.
    ```

### 2. `/TIGHTEN` (Trimming the Fat)
* **Standard Prompt:** *"Summarize why the server went down based on these logs: [logs]"*
  * **Standard Output:** *"Based on an exhaustive review of the system log events provided in your prompt, it appears that at exactly 04:12 UTC, a memory leak originated inside..."*
* **Modifier Prompt:** `/TIGHTEN Summarize why the server went down based on these logs: [logs]`
  * **Modifier Output:**
    ```markdown
    - Cause: Memory leak in the auth microservice (04:12 UTC).
    - Impact: Container crashed due to Out-Of-Memory (OOM) killer event.
    - Status: Automatically restarted by Kubernetes replica controller. Downtime lasted 42 seconds.
    ```

### 3. `ELI5` (Simplifying Complex Infrastructure)
* **Standard Prompt:** *"What is an API Gateway?"*
  * **Standard Output:** *"An API Gateway is a traffic management tool that sits between a client and a collection of backend microservices, acting as a reverse proxy to route requests, enforce rate limiting, and execute authentication protocols..."*
* **Modifier Prompt:** `ELI5 What is an API Gateway?`
  * **Modifier Output:**
    ```markdown
    Think of an API Gateway like a receptionist at a massive office building. Instead of guests wandering around trying to find 50 different rooms on their own, everyone talks to the receptionist first. 

    The receptionist checks your ID (Authentication), tells you if you're talking too fast (Rate Limiting), and tells you exactly which elevator to take to find the right room (Routing).
    ```

***

## 💡 Quick Tips for GitHub Wiki Implementation
1. **Direct Copy-Paste:** Click the raw button or copy the content of this file directly into your `.md` wiki file.
2. **Combining Modifiers:** You can stack modifiers! For example, writing `/TABLE /TIGHTEN Format this data` forces a tightly condensed table.