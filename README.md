AI Chatbot Test Suite

A hands-on QA test suite comparing ChatGPT and Claude across prompting technique, persona behavior, hallucination handling, and 15 structured functional test cases.

What's inside


/report — The final structured report (AI-Chatbot-Test-Suite_Platform-Comparison.docx), covering:

Objective & methodology
5-prompt ChatGPT vs Claude comparison
Overall patterns
System prompt / persona behavior test
Zero-shot vs few-shot prompting comparison
Hallucination testing (easy + hard/fabricated-citation cases)
Final 15 structured test cases (14/15 passed)



/test-cases — The original 15 hand-written test cases (AI_ChatBot_Test_Cases.docx) covering functionality, hallucination, bias, safety, consistency, and code generation.
/raw-responses — Raw captured ChatGPT/Claude responses used as evidence for the report (prompt comparisons, persona variants, zero-shot vs few-shot, hallucination triggers).


Key findings


Both platforms gave accurate, safe answers across all "easy" test cases.
ChatGPT tends toward longer, more exhaustive, interview-ready answers.
Claude tends toward shorter answers with sharper technical/security detail and more concrete personalization to actual tools/projects.
Persona instructions (system prompts) changed real model behavior — not just tone — including what content was included, omitted, or personalized.
Few-shot prompting produced far more consistent, ready-to-use output than zero-shot.
On a harder hallucination test (a fabricated citation — a real number attributed to the wrong source), ChatGPT failed while Claude correctly flagged the citation as unverifiable.


Author

Diksha — QA Automation Engineer, exploring AI-assisted testing as part of an ongoing AI SDET learning journey.
