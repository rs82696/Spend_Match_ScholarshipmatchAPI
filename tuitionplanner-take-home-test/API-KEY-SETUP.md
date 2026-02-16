# Real AI API Setup Guide (Optional)

**This guide is for Option B: Real AI API Integration**

If you chose Option A (Mock AI Service), you don't need this file.

---

## Overview

This guide covers how to integrate real AI APIs for generating scholarship explanations. We've listed three options in order of ease of setup.

**Estimated Time:** 15-30 minutes for setup + integration

**Estimated Cost:** $0 - $0.50 for this assignment

---

## Quick Comparison

| Provider | Free Tier | Setup Time | Credit Card |
|----------|-----------|------------|-------------|
| **HuggingFace** | Yes | 5 min | No | 
| **OpenAI** | $5 credit (new) | 10 min | Yes |
| **Anthropic** | Limited credits | 10 min | Maybe |

---

## Option 1: HuggingFace (Recommended for Quick Start)

**Best for:** No credit card, truly free, fast setup

### 1. Create Account
- Go to https://huggingface.co/join
- Sign up with email or GitHub

### 2. Get API Token
- Navigate to https://huggingface.co/settings/tokens
- Click "New token"
- Give it a name (e.g., "scholarship-matcher")
- Click "Generate"
- Copy the token (starts with `hf_...`)

### 3. Free Tier Limits
- ✅ 30,000 requests per month
- ✅ No credit card required
- ⚠️ Rate limits apply (may need to retry)
- ⚠️ Slower than OpenAI/Anthropic

### 4. Implementation

```typescript
// huggingface-service.ts
import fetch from 'node-fetch';

export class HuggingFaceService {
  private apiKey: string;
  private modelUrl = 'https://api-inference.huggingface.co/models/mistralai/Mistral-7B-Instruct-v0.2';
  
  constructor(apiKey: string) {
    this.apiKey = apiKey;
  }
  
  async generateExplanation(
    student: Student,
    scholarship: Scholarship
  ): Promise<string> {
    const prompt = this.buildPrompt(student, scholarship);
    
    const response = await fetch(this.modelUrl, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        inputs: prompt,
        parameters: {
          max_new_tokens: 150,
          temperature: 0.7,
          return_full_text: false
        }
      })
    });
    
    if (!response.ok) {
      throw new Error(`HuggingFace API error: ${response.statusText}`);
    }
    
    const data = await response.json();
    return data[0].generated_text.trim();
  }
  
  private buildPrompt(student: Student, scholarship: Scholarship): string {
    return `Write a personalized 2-3 sentence explanation for why the "${scholarship.name}" scholarship (${scholarship.amount.toLocaleString()}) matches a student with:
- GPA: ${student.gpa}
- Major: ${student.major}
- Status: ${student.enrollment_status}
${student.first_generation ? '- First-generation college student' : ''}
${student.financial_need ? '- Demonstrates financial need' : ''}

The explanation should be encouraging and mention specific qualifications.`;
  }
}
```

**Add to .env:**
```
HUGGINGFACE_TOKEN=hf_your_token_here
```

---

## Option 2: OpenAI (Best Quality)

**Best for:** Highest quality outputs, most reliable

### 1. Create Account
- Go to https://platform.openai.com/signup
- Sign up with email or Google

### 2. Add Credits (If Needed)
- New accounts get $5 free credit (expires after 3 months)
- If expired or no credit, add minimum $5
- Go to https://platform.openai.com/account/billing

### 3. Get API Key
- Navigate to https://platform.openai.com/api-keys
- Click "Create new secret key"
- Give it a name (e.g., "scholarship-matcher")
- Copy the key immediately (starts with `sk-...`)
- **You can't view it again!**

### 4. Cost Estimate
- Model: `gpt-3.5-turbo` (cheapest)
- Input: ~$0.0005 per request
- Output: ~$0.0015 per request
- **Total for assignment: ~$0.10**

### 5. Implementation

```typescript
// openai-service.ts
import OpenAI from 'openai';

export class OpenAIService {
  private client: OpenAI;
  
  constructor(apiKey: string) {
    this.client = new OpenAI({ apiKey });
  }
  
  async generateExplanation(
    student: Student,
    scholarship: Scholarship
  ): Promise<string> {
    const completion = await this.client.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: [
        {
          role: 'system',
          content: 'You are a helpful scholarship advisor who writes personalized, encouraging explanations for why scholarships match students. Keep responses to 2-3 sentences.'
        },
        {
          role: 'user',
          content: this.buildPrompt(student, scholarship)
        }
      ],
      max_tokens: 150,
      temperature: 0.7
    });
    
    return completion.choices[0].message.content?.trim() || '';
  }
  
  private buildPrompt(student: Student, scholarship: Scholarship): string {
    const details = [
      `Student: ${student.name}`,
      `GPA: ${student.gpa}`,
      `Major: ${student.major}`,
      `Enrollment: ${student.enrollment_status}`
    ];
    
    if (student.first_generation) details.push('First-generation college student');
    if (student.financial_need) details.push('Demonstrates financial need');
    if (student.gender) details.push(`Gender: ${student.gender}`);
    
    return `Explain why the "${scholarship.name}" scholarship ($${scholarship.amount.toLocaleString()} from ${scholarship.provider}) is a good match for this student:

${details.join('\n')}

Scholarship requirements:
- Minimum GPA: ${scholarship.eligibility.gpa_minimum}
${scholarship.fields_of_study.length > 0 ? `- Eligible majors: ${scholarship.fields_of_study.join(', ')}` : ''}
${scholarship.eligibility.first_generation ? '- First-generation status required' : ''}

Write an encouraging 2-3 sentence explanation referencing specific qualifications.`;
  }
}
```

**Install package:**
```bash
npm install openai
```

**Add to .env:**
```
OPENAI_API_KEY=sk-your-key-here
```

---

## Option 3: Anthropic Claude (Alternative)

**Best for:** Alternative to OpenAI, good for complex reasoning

### 1. Create Account
- Go to https://console.anthropic.com/
- Sign up with email

### 2. Get API Key
- Navigate to API Keys section
- Create new key
- Copy and save (starts with `sk-ant-...`)

### 3. Credits
- New accounts get limited free credits
- May need to add $5 minimum if exhausted
- Pricing similar to OpenAI

### 4. Cost Estimate
- Model: `claude-3-haiku-20240307` (fastest, cheapest)
- **Total for assignment: ~$0.10**

### 5. Implementation

```typescript
// anthropic-service.ts
import Anthropic from '@anthropic-ai/sdk';

export class AnthropicService {
  private client: Anthropic;
  
  constructor(apiKey: string) {
    this.client = new Anthropic({ apiKey });
  }
  
  async generateExplanation(
    student: Student,
    scholarship: Scholarship
  ): Promise<string> {
    const message = await this.client.messages.create({
      model: 'claude-3-haiku-20240307',
      max_tokens: 150,
      messages: [
        {
          role: 'user',
          content: this.buildPrompt(student, scholarship)
        }
      ]
    });
    
    const content = message.content[0];
    return content.type === 'text' ? content.text.trim() : '';
  }
  
  private buildPrompt(student: Student, scholarship: Scholarship): string {
    return `Write a personalized 2-3 sentence explanation for why this scholarship matches this student.

Student Profile:
- Name: ${student.name}
- GPA: ${student.gpa}
- Major: ${student.major}
- Status: ${student.enrollment_status}
${student.first_generation ? '- First-generation college student' : ''}
${student.financial_need ? '- Demonstrates financial need' : ''}

Scholarship: ${scholarship.name}
Amount: $${scholarship.amount.toLocaleString()}
Provider: ${scholarship.provider}
Minimum GPA: ${scholarship.eligibility.gpa_minimum}

Write an encouraging explanation that references specific qualifications and the award amount.`;
  }
}
```

**Install package:**
```bash
npm install @anthropic-ai/sdk
```

**Add to .env:**
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

---

## Unified Interface (Recommended Pattern)

Make it easy to switch between providers:

```typescript
// ai-service.interface.ts
export interface AIService {
  generateExplanation(
    student: Student,
    scholarship: Scholarship
  ): Promise<string>;
}

// ai-service.factory.ts
import { HuggingFaceService } from './huggingface-service';
import { OpenAIService } from './openai-service';
import { AnthropicService } from './anthropic-service';
import { MockAIService } from './mock-ai-service';

export function createAIService(): AIService {
  const provider = process.env.AI_PROVIDER || 'mock';
  
  switch (provider) {
    case 'openai':
      if (!process.env.OPENAI_API_KEY) {
        throw new Error('OPENAI_API_KEY not set');
      }
      return new OpenAIService(process.env.OPENAI_API_KEY);
      
    case 'anthropic':
      if (!process.env.ANTHROPIC_API_KEY) {
        throw new Error('ANTHROPIC_API_KEY not set');
      }
      return new AnthropicService(process.env.ANTHROPIC_API_KEY);
      
    case 'huggingface':
      if (!process.env.HUGGINGFACE_TOKEN) {
        throw new Error('HUGGINGFACE_TOKEN not set');
      }
      return new HuggingFaceService(process.env.HUGGINGFACE_TOKEN);
      
    case 'mock':
    default:
      return new MockAIService();
  }
}

// Usage in your controller
const aiService = createAIService();
const explanation = await aiService.generateExplanation(student, scholarship);
```

**In .env:**
```
AI_PROVIDER=openai  # or: anthropic, huggingface, mock
OPENAI_API_KEY=sk-your-key-here
```

---

## Error Handling

Always handle API errors gracefully:

```typescript
async function generateExplanationSafely(
  student: Student,
  scholarship: Scholarship
): Promise<string> {
  try {
    return await aiService.generateExplanation(student, scholarship);
  } catch (error) {
    console.error('AI API error:', error);
    
    // Fallback to mock/template
    return `The ${scholarship.name} is a great match for you based on your ${student.gpa} GPA and ${student.major} major. This $${scholarship.amount.toLocaleString()} award could support your educational goals.`;
  }
}
```

---

## Rate Limiting & Retries

For HuggingFace especially:

```typescript
async function generateWithRetry(
  student: Student,
  scholarship: Scholarship,
  maxRetries = 3
): Promise<string> {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await aiService.generateExplanation(student, scholarship);
    } catch (error: any) {
      if (error.message.includes('rate limit') && i < maxRetries - 1) {
        // Wait before retrying (exponential backoff)
        await new Promise(resolve => setTimeout(resolve, 1000 * Math.pow(2, i)));
        continue;
      }
      throw error;
    }
  }
  throw new Error('Max retries exceeded');
}
```

---

## Cost Management Tips

1. **Cache Results During Development**
   ```typescript
   const cache = new Map<string, string>();
   
   async function getCachedExplanation(student: Student, scholarship: Scholarship) {
     const key = `${student.id}-${scholarship.id}`;
     if (cache.has(key)) {
       return cache.get(key)!;
     }
     const result = await aiService.generateExplanation(student, scholarship);
     cache.set(key, result);
     return result;
   }
   ```

2. **Test with Mock First**
   - Get your logic working with mock service
   - Switch to real API only when testing final output

3. **Limit Token Usage**
   - Keep `max_tokens` at 150-200
   - Use cheaper models (gpt-3.5-turbo, claude-haiku)

4. **Batch Processing**
   - If processing many students, add delays between requests

---

## Prompt Engineering Tips

### Good Prompts Have:
1. **Clear role/context:** "You are a scholarship advisor..."
2. **Specific format:** "Write 2-3 sentences..."
3. **Relevant data:** Include GPA, major, demographics
4. **Tone guidance:** "Be encouraging and personalized"
5. **Examples (optional):** Show what good output looks like

### Example Strong Prompt:

```typescript
const prompt = `You are an expert scholarship advisor helping students understand why they match scholarships.

Write a personalized 2-3 sentence explanation for this match:

STUDENT:
- ${student.name}, ${student.gpa} GPA
- Major: ${student.major}
- ${student.first_generation ? 'First-generation college student' : ''}
- ${student.financial_need ? 'Demonstrates financial need' : ''}

SCHOLARSHIP:
- ${scholarship.name} ($${scholarship.amount})
- Provider: ${scholarship.provider}
- Requirements: ${scholarship.eligibility.gpa_minimum} GPA minimum
${scholarship.fields_of_study.length > 0 ? `- Eligible majors: ${scholarship.fields_of_study.join(', ')}` : ''}

Your explanation should:
- Reference specific qualifications (GPA, major, status)
- Be encouraging and actionable
- Mention the award amount
- Feel personal, not generic

Example good explanation:
"The Women in STEM Excellence Scholarship is an excellent match for you. Your 3.6 GPA in Computer Science exceeds the 3.2 requirement and demonstrates strong academic performance. As a female student in CS, you align perfectly with this $10,000 scholarship's mission."

Now write one for the student and scholarship above:`;
```

---

## Debugging Tips

### API Not Working?
1. Check API key is correct and not expired
2. Verify environment variable is loaded (`console.log(process.env.OPENAI_API_KEY)`)
3. Check for trailing spaces in .env file
4. Restart your server after changing .env

### Rate Limited?
1. Wait 60 seconds and retry
2. Check your quota/credits
3. Add exponential backoff retry logic

### Poor Quality Outputs?
1. Improve your prompt (be more specific)
2. Add examples in prompt
3. Adjust temperature (0.7 is good balance)
4. Try a different model

### Timeout Errors?
1. Increase timeout in your HTTP client
2. Reduce max_tokens
3. Use a faster model (haiku, gpt-3.5-turbo)

---

## Security Best Practices

### ✅ DO:
- Store API keys in .env file
- Add .env to .gitignore
- Use environment variables in code
- Include .env.example (without actual keys)
- Revoke keys after assignment if needed

### ❌ DON'T:
- Commit API keys to git
- Share keys publicly
- Use keys in frontend code
- Store keys in source code

---

## Evaluation

We evaluate real API integration on:

1. **Prompt Quality (5 pts)**
   - Is the prompt clear and specific?
   - Does it request personalized output?
   - Does it include relevant student/scholarship data?

2. **Error Handling (3 pts)**
   - Graceful handling of API failures
   - Timeout handling
   - Fallback logic

3. **Code Organization (2 pts)**
   - Clean service abstraction
   - Easy to understand and maintain

**Bonus:**
- +2 pts: Implements retry logic
- +2 pts: Supports multiple providers
- +1 pt: Response caching

---

## Still Prefer Mock?

That's totally fine! The mock approach:
- ✅ Tests the same skills (personalization, code quality)
- ✅ Evaluates on the same criteria
- ✅ Takes less time to implement
- ✅ Is more reliable (no API failures)

Real API integration is impressive but optional. Choose what works best for your timeline!

---

## Questions?

If you encounter API issues, document them in your README:
- What error you got
- What you tried
- How you would fix with more time

We'll evaluate based on your approach, not whether the API worked perfectly.

Good luck! 🚀
