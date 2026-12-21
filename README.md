# Sai Krishna Gedda

**Full-stack engineer at TCS** · Chennai, India

I build financial applications at TCS. In my own projects, I work on AI support tools and developer workflows with Python, FastAPI and React.

[Portfolio](https://sai-krishna-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/skai1001/) · [Email](mailto:geddasaikrishna@gmail.com)

## Selected projects

### [Relay](https://relay-ai-support-lemon.vercel.app/) · Customer support

Ask **“Where can I get a receipt?”** to find the invoice policy. Then ask for your account number to see how Relay handles a question the help center can’t answer.

The public demo searches 19 articles and shows the source text. My local RAG version uses Nomic embeddings and Llama 3.2. I wrote 31 retrieval checks, including six questions that should return no match.

### [Android Agent Hub](https://github.com/Sai-Krishna1001/agent-hub) · Developer tools

A Claude Code toolkit for Android teams with 27 specialist agents and 15 reusable skills. Each agent has a defined scope and permissions. Python checks run in GitHub Actions to catch invalid definitions.

## A bug that changed how I test AI

A reset link **expires after 30 minutes**. My model said it would **arrive within 30 minutes**. It cited the right article and still made a promise the policy never made.

I added a check for numeric claims. When a price or deadline fails that check, Relay shows the original policy excerpt.
