## Q3. Given the prompt “Tell me about college exams,” analyze its weaknesses and refine it by adding suitable instructions, context, and constraints.

This question is very simple.

You need to:

1. Show the weak prompt.
2. Execute it.
3. Create an improved prompt.
4. Execute it.
5. Compare both outputs.

---

# Simplified Code

```python id="q3simple"
from groq import Groq

client = Groq(api_key="YOUR_GROQ_API_KEY")

# Original Prompt
prompt1 = "Tell me about college exams."

response1 = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[{"role": "user", "content": prompt1}]
)

print("ORIGINAL PROMPT OUTPUT")
print(response1.choices[0].message.content)

print("\n" + "="*50 + "\n")

# Refined Prompt
prompt2 = """
You are a college examination assistant.

Explain college examination rules for first-year undergraduate students.

Instructions:
1. Use simple language.
2. Keep the answer within 150 words.
3. Explain attendance requirements.
4. Explain examination hall rules.
5. Explain malpractice rules.
6. Give one example.
"""

response2 = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[{"role": "user", "content": prompt2}]
)

print("REFINED PROMPT OUTPUT")
print(response2.choices[0].message.content)
```

---

# Aim

To analyze the weaknesses of a basic prompt and improve it using context, instructions, and constraints.

---

# Original Prompt

```text id="q3orig"
Tell me about college exams.
```

---

# Weaknesses of Original Prompt

1. Too vague.
2. No specific context.
3. No target audience.
4. No word limit.
5. No instructions on what topics to cover.
6. May generate a broad or unfocused response.

---

# Refined Prompt

```text id="q3ref"
You are a college examination assistant.

Explain college examination rules for first-year undergraduate students.

Instructions:
1. Use simple language.
2. Keep the answer within 150 words.
3. Explain attendance requirements.
4. Explain examination hall rules.
5. Explain malpractice rules.
6. Give one example.
```

---

# Comparison

| Original Prompt   | Refined Prompt                         |
| ----------------- | -------------------------------------- |
| Vague and general | Specific and focused                   |
| No instructions   | Clear instructions provided            |
| No context        | Context is provided                    |
| No constraints    | Word limit and topics specified        |
| Output may vary   | Output is more relevant and consistent |

---

# Result

```text id="q3result"
The original prompt produced a broad response, while the refined prompt generated a more focused and relevant answer. Adding context, instructions, and constraints improved the quality of the output.
```

### Viva Answer

**How was the prompt improved?**

The prompt was improved by adding:

* Role (college examination assistant)
* Context (first-year students)
* Instructions (topics to cover)
* Constraints (simple language and word limit)

This made the response more accurate and relevant.
