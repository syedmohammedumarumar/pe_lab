Yes. If you understand the **structure** of this code, you can solve almost all the questions in your lab.

The pattern is always:

```text
1. Create Prompt
2. Send Prompt to LLM
3. Get Response
4. Print Response
5. Compare/Analyze if required
```

So first learn this **master template**.

## Master Template

```python
!pip install -q groq

from groq import Groq

client = Groq(api_key="YOUR_GROQ_API_KEY")

prompt = """
YOUR PROMPT HERE
"""

response = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[
        {
            "role": "user",
            "content": prompt
        }
    ]
)

print(response.choices[0].message.content)
```

---

# Question 1 (Zero-Shot)

```python
!pip install -q groq

from groq import Groq

client = Groq(api_key="YOUR_GROQ_API_KEY")

questions = [
    "What is the minimum attendance required to appear for semester examinations?",
    "What happens if a student is caught cheating during an examination?",
    "Can I enter the examination hall after the exam has started?"
]

for q in questions:

    prompt = f"""
You are a college examination assistant.

Answer the student's question about examination rules clearly and accurately.

Requirements:
- Use simple language
- Keep the answer within 100 words
- Answer only examination-related queries

Question:
{q}
"""

    response = client.chat.completions.create(
        model="openai/gpt-oss-120b",
        messages=[
            {
                "role": "user",
                "content": prompt
            }
        ]
    )

    print("\n" + "="*60)
    print("QUESTION:")
    print(q)
    print("\nANSWER:")
    print(response.choices[0].message.content)
```

---

# Question 2 (Few-Shot)

The only change is adding examples.

```python
!pip install -q groq

from groq import Groq

client = Groq(api_key="YOUR_GROQ_API_KEY")

prompt = """
You are a college examination assistant.

Example 1

Question:
What is attendance shortage?

Answer:
Attendance shortage occurs when a student fails to meet the minimum attendance percentage required by the institution.

Example 2

Question:
What is malpractice in examinations?

Answer:
Malpractice refers to unfair means used during examinations, such as copying or using unauthorized materials.

Now answer the following question.

Question:
Can a student write a supplementary examination?

Answer:
"""

response = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[
        {
            "role": "user",
            "content": prompt
        }
    ]
)

print(response.choices[0].message.content)
```

---

# Question 3 (Prompt Refinement)

### Weak Prompt

```python
prompt = "Tell me about college exams."
```

### Refined Prompt

```python
prompt = """
You are a college examination assistant.

Explain college examination rules for first-year students.

Requirements:
- Use simple language
- Maximum 150 words
- Explain attendance rules
- Explain malpractice rules
- Give one example
"""
```

Execute both prompts and compare outputs.

---

# What You Need To Remember

For the exam, remember only these 4 types:

| Type           | Formula                                     |
| -------------- | ------------------------------------------- |
| Zero-Shot      | Instruction + Question                      |
| Few-Shot       | Examples + Question                         |
| Refined Prompt | Role + Context + Instructions + Constraints |
| Comparison     | Run both prompts and compare outputs        |

### Shortcut

**Zero-Shot**

```text
Instruction + Task
```

**Few-Shot**

```text
Example + Example + Task
```

**Refined Prompt**

```text
Role + Context + Instructions + Constraints
```

If you master these first 4 questions, you'll understand the pattern used in most of the remaining question bank.
