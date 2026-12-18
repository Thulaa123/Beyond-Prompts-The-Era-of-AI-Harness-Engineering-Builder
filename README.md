# Beyond Prompts: The Era of AI Harness Engineering

> Going from writing good prompts to building the **harness** around an AI model: the instructions, context, tools and checks that make it reliable.

---

## 📖 About

Prompt engineering is about what you say to a model. **Harness engineering** is about everything around the model that turns it into a dependable system:

| Layer | What you design | Example |
|---|---|---|
| **Prompt** | The instruction itself | Role, task, format, examples |
| **Context** | What the model knows when it answers | Retrieved docs, user data, conversation memory |
| **Tools** | What the model can *do* | Search, APIs, code execution, file access |
| **Harness** | How it all runs together | Loops, guardrails, evaluation, retries, human review |

This repository collects material, resources and builder examples for moving from one-off prompts to well-engineered AI harnesses.

---

## 🧭 Learning Path

1. **Master the prompt.** Learn clear structure, specificity, examples and personas.
2. **Engineer the context.** Give the model the right information at the right time.
3. **Add tools.** Let the model act, not just answer.
4. **Build the harness.** Wrap it all in loops, checks and evaluation so it works every time.

---

## 📚 Resources

### Google: Prompt Engineering Foundations

| Resource | Description |
|---|---|
| [Gemini for Google Workspace Prompting Guide 101 (PDF)](https://services.google.com/fh/files/misc/gemini_for_workspace_prompt_guide_october_2024_digital_final.pdf) | A practical handbook of prompts for everyday work in Gmail, Docs, Sheets, Meet and more, with role-based examples. |
| [Introduction to Prompt Design (Gemini / Vertex AI docs)](https://docs.cloud.google.com/gemini/platform/models/prompts/introduction-prompt-design?hl=en) | Official documentation on how prompts are structured and how to design them for Gemini models. |
| [What is Prompt Engineering?](https://cloud.google.com/discover/what-is-prompt-engineering?hl=en) | An overview of prompt engineering: what it is, the main prompt types and why it matters. |
| [Best Practices for Prompt Engineering](https://cloud.google.com/blog/products/application-development/five-best-practices-for-prompt-engineering) | A Google Cloud blog post with practical tips: know the model, be specific, use context, give examples, experiment with personas and try chain-of-thought. |

---

## ✅ Prompting Quick Reference

- **Be specific.** State the task, audience, length and format.
- **Give context.** Include the background the model needs and nothing it doesn't.
- **Show examples.** One or two good examples beat a paragraph of description.
- **Assign a persona.** "You are a senior reviewer…" frames the response.
- **Ask for reasoning.** Step-by-step thinking helps on complex tasks.
- **Iterate.** Treat prompts like code: test, compare and refine.

---

## 🗂️ Repository Structure

```
.
├── README.md        # You are here
└── ...              # Slides, examples and builder code (coming soon)
```

---

## 🤝 Contributing

Contributions are welcome! To add a resource or example:

1. Fork this repository
2. Create a branch: `git checkout -b add-my-resource`
3. Commit your changes: `git commit -m "Add <resource>"`
4. Push and open a Pull Request

---

## 👤 Author

**Thulaa123** · [GitHub](https://github.com/Thulaa123)

⭐ If you find this useful, give the repo a star!
