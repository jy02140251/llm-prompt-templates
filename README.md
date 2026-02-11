# LLM Prompt Templates

Battle-tested prompt templates for common AI tasks.

## Installation

```bash
npm install llm-prompt-templates
```

## Categories

### Coding
- Code review
- Bug fixing
- Code explanation
- Test generation
- Documentation
- Refactoring

### Writing
- Blog posts
- Technical docs
- Email drafts
- Summarization

### Analysis
- Data analysis
- Sentiment analysis
- Entity extraction
- Classification

## Usage

```typescript
import { getPrompt, fillPrompt } from 'llm-prompt-templates';

// Get a prompt
const prompt = getPrompt('coding/code-review');

// Fill variables
const filled = fillPrompt('coding/code-review', {
  code: myCode,
  language: 'typescript',
  focus: 'security',
});

// Use with any LLM
const response = await openai.chat.completions.create({
  model: 'gpt-4',
  messages: [{ role: 'user', content: filled }],
});
```

## Example Prompts

### Code Review
```
Review this {language} code for {focus}:

```{language}
{code}
```

Provide:
1. Issues found (severity: high/medium/low)
2. Suggested fixes
3. Best practices recommendations
```

### Summarization
```
Summarize the following text in {sentences} sentences.
Focus on: {focus}
Tone: {tone}

Text:
{text}
```

## License

MIT