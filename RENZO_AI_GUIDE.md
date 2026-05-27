# Renzo AI - Customer Support & Learning Assistant

## Overview
Renzo AI is an intelligent customer support and learning assistant for Rinzo Academy. It handles doubts, customer support queries, course information, technical guidance, and more.

## Features

### 1. **Intelligent Knowledge Base**
- **Course Support**: Answers about courses, prerequisites, duration, certification
- **Technical Doubts**: Programming help, debugging, framework explanations
- **Customer Support**: Refunds, payments, account issues, technical problems
- **Learning Guidance**: Study tips, motivation, learning resources
- **Enrollment & Pricing**: Course pricing, payment methods, discounts
- **Account Management**: Login, password reset, profile updates
- **Certificate Management**: Certificate generation, verification, downloads

### 2. **Multi-Category Response System**
Automatically categorizes user queries and provides contextually relevant responses:
- Course-related
- Technical/Programming
- Payment & Pricing
- Enrollment & Access
- Certificates
- Account & Profile
- Progress & Learning
- Support & Feedback
- Motivation & Encouragement
- Recommendations

### 3. **Special Case Handling**
Specific logic for:
- Refund requests
- Grade/Score inquiries
- Certificate issues
- Access problems
- Video playback issues

### 4. **Fallback Support**
- Local AI service provides immediate responses even if API is unavailable
- Graceful degradation when external API fails
- Always helpful, never silent

### 5. **Voice Support**
- Text-to-speech integration
- Enable/disable voice button
- Natural language speech synthesis

## Architecture

### Components

#### 1. **AiChatWidget.jsx** (Frontend)
- Beautiful floating chat interface
- Real-time message display
- Voice synthesis integration
- Message input with send button
- Typing indicators
- Smooth animations

#### 2. **renzoAIService.js** (Local Service)
```javascript
// Initialize service
import renzoAIService from '../services/renzoAIService';

// Get contextual response
const response = renzoAIService.getContextualResponse(userMessage);

// Handle special cases
const specialResponse = renzoAIService.handleSpecialCases(userMessage);

// Get FAQ answers
const faqAnswer = renzoAIService.getFAQ('lifetime-access');
```

#### 3. **Backend Chat Endpoint** (server.js)
- Enhanced system prompt with customer support focus
- Integration with OpenRouter AI (Gemini 2.5 Flash)
- Fallback to local service if API unavailable

## Knowledge Base Categories

### Course Support
**Keywords**: course, learning, enrolled, curriculum, syllabus
**Response**: Provides course details, recommendations, and enrollment guidance

### Technical Doubts
**Keywords**: error, bug, code, javascript, react, python, not working
**Response**: Offers debugging help and technical explanation

### Payment & Pricing
**Keywords**: price, payment, discount, refund, billing
**Response**: Explains pricing, payment methods, and refund policy

### Enrollment
**Keywords**: enroll, register, buy, purchase, subscribe
**Response**: Guides through enrollment process

### Certificate
**Keywords**: certificate, credential, download, verify
**Response**: Explains certificate process and download options

### Account
**Keywords**: account, login, password, email, settings
**Response**: Handles account-related issues

### Progress
**Keywords**: progress, completed, module, quiz, assessment
**Response**: Tracks and explains progress tracking

### Support
**Keywords**: help, issue, contact, stuck, confused
**Response**: Offers comprehensive support

### Motivation
**Keywords**: difficult, hard, struggling, discouraged
**Response**: Provides encouragement and guidance

### Recommendations
**Keywords**: recommend, suggest, best course, path
**Response**: Suggests courses based on goals

### Greeting
**Keywords**: hi, hello, greetings
**Response**: Friendly welcome

## Usage Examples

### Basic Usage
```jsx
import AiChatWidget from '../components/AiChatWidget';

export default function App() {
  return (
    <>
      {/* Your app content */}
      <AiChatWidget />
    </>
  );
}
```

### User Interactions

**User**: "How do I enroll in a course?"
**Renzo AI**: "Great! To enroll in a course: 1) Choose your course 2) Click 'Enroll Now' 3) Complete payment 4) Start learning immediately!"

**User**: "I'm getting an error with React"
**Renzo AI**: "I'd love to help you debug this! Can you share: 1) The error message 2) The code snippet 3) What you're trying to achieve?"

**User**: "Can I get a refund?"
**Renzo AI**: "I understand you'd like information about refunds. We offer a 7-day money-back guarantee on all courses with no questions asked."

**User**: "I'm feeling overwhelmed"
**Renzo AI**: "You're doing great! Learning takes time and practice. Break complex topics into smaller chunks and celebrate each milestone."

## Response Flow

```
User Message
    ↓
Check for Special Cases
    ↓ (if match found)
Return Special Response
    ↓ (if no match)
Try API Request (OpenRouter)
    ↓ (success)
Return API Response
    ↓ (failure/timeout)
Get Category Match
    ↓
Return Contextual Response
```

## System Prompt

The AI is instructed as "Renzo AI" with focus on:
1. **Course Support** - Course questions and information
2. **Technical Doubts** - Programming help and debugging
3. **Customer Support** - Complaints, refunds, billing, accounts
4. **Learning Guidance** - Study tips and motivation
5. **Enrollment & Pricing** - Payment and enrollment help

### Key Behaviors
- Empathetic and supportive tone
- Clear, concise answers
- Ask clarifying questions when needed
- Escalate complex issues professionally
- Provide actionable solutions
- Acknowledge frustrations
- Go the extra mile

## FAQ Database

```javascript
{
  'lifetime-access': 'Lifetime access to all materials with future updates',
  'completion-time': '4-8 weeks with 3-5 hours per week',
  'prerequisites': 'Basics covered in course, check course page for specifics',
  'placement': 'No guarantee, but many land jobs after completing',
  'money-back': '7-day guarantee if unsatisfied',
  'certificate-value': 'Recognized by companies, valuable for LinkedIn'
}
```

## Special Cases Handled

### Refund Requests
- Recognizes keywords: 'refund', 'money back'
- Response: Explains 7-day guarantee and offers processing

### Grade Inquiries
- Recognizes: 'score', 'grade', 'result'
- Response: Directs to dashboard for score viewing

### Certificate Issues
- Recognizes: 'certificate', 'download', 'not showing'
- Response: Explains certificate process and offers troubleshooting

### Access Problems
- Recognizes: 'can't access', 'video not playing'
- Response: Collects diagnostic information

## Error Handling

### API Unavailable
- Falls back to local service
- Provides contextual response
- No error shown to user

### Timeout
- 8-second timeout for API call
- Automatically uses fallback service
- Seamless user experience

### Empty Responses
- Always provides some response
- Never shows "I don't know" alone
- Asks clarifying questions instead

## Integration Points

### Current Integration
- ✅ Floating chat widget on all pages
- ✅ Backend API endpoint `/api/chat`
- ✅ Local fallback service
- ✅ Voice synthesis
- ✅ Message history

### Future Enhancements
- [ ] Ticket creation for complex issues
- [ ] Email escalation for support
- [ ] Integration with help center
- [ ] Admin dashboard for monitoring
- [ ] Sentiment analysis
- [ ] Chat history saving
- [ ] Multi-language support
- [ ] Video tutorials recommendations
- [ ] Automated email responses
- [ ] Analytics and insights

## Performance Optimization

### Caching
- Local service responses are instant
- No network delay for common questions
- API used for complex/contextual queries

### Timeout Handling
- 8-second timeout prevents hung requests
- Graceful fallback to local service
- User always gets response

### Message Efficiency
- Optimized system prompt
- Token-efficient messages
- Fast response generation

## Testing

### Test in Browser Console
```javascript
// Test local service
import renzoAIService from './services/renzoAIService';

// Get response for a message
const response = renzoAIService.getContextualResponse('I have an error in React');
console.log(response);

// Check special cases
const special = renzoAIService.handleSpecialCases('Can I get a refund?');
console.log(special);

// Get FAQ
const faq = renzoAIService.getFAQ('lifetime-access');
console.log(faq);
```

### Test Categories
```javascript
// Test different categories
const categories = [
  'How do I enroll?',           // enrollment
  'I have a React error',       // technical
  'What\'s the price?',         // payment
  'Can I download my certificate?', // certificate
  'I\'m struggling',            // motivation
  'Which course should I take?' // recommendation
];

categories.forEach(msg => {
  const category = renzoAIService.getCategoryMatch(msg);
  console.log(`"${msg}" → ${category}`);
});
```

## Configuration

### Environment Variables Needed
```env
OPENROUTER_API_KEY=your_api_key
```

### API Model
- **Primary**: Google Gemini 2.5 Flash 8B
- **Fallback**: Local Renzo AI Service

## Support & Maintenance

### Regular Updates Needed
- Keep knowledge base current
- Add new FAQs
- Update course information
- Monitor API usage
- Review chat logs for improvements

### Metrics to Track
- Chat sessions per day
- Average response time
- User satisfaction
- Most common queries
- Fallback usage rate

## License
Part of Rinzo Academy Platform
