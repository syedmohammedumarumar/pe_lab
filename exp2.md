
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