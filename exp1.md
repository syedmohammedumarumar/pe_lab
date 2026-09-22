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