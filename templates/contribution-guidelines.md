# Contribution Guidelines

Guidelines for adding and maintaining content in the GRACE knowledge base.

## Content Standards

### Writing Style
- Use clear, concise language accessible to the target audience
- Include practical examples and actionable guidance
- Structure content with clear headings and logical flow
- Use bullet points and numbered lists for readability

### Metadata Requirements
All content files must include proper frontmatter metadata. See `METADATA.md` for the complete structure.

Required fields:
- `title` - Descriptive title for the content
- `category` - Primary knowledge base category
- `content_type` - Type of content (guide, template, etc.)
- `audience` - Target audience(s)
- `complexity` - Complexity level
- `ai_training_priority` - Importance for AI training

### File Organization
- Place files in appropriate category directories
- Use descriptive, kebab-case filenames
- Include README.md files in each directory
- Link related content using relative paths

## Content Types and Templates

### Concept Documents
Use for foundational knowledge and principles:
```markdown
# Title

## Overview
Brief introduction to the concept

## Key Principles
Core ideas and frameworks

## Implementation Considerations
Practical guidance for application

## Related Concepts
Links to related knowledge base content
```

### Implementation Guides
Use for step-by-step instructions:
```markdown
# Title

## Prerequisites
What readers need before starting

## Step-by-Step Process
1. Numbered steps with clear actions
2. Include expected outcomes
3. Provide troubleshooting guidance

## Validation and Testing
How to verify successful implementation

## Next Steps
What to do after completion
```

### Templates
Provide ready-to-use documents:
```markdown
# Template: [Template Name]

## Purpose
What this template accomplishes

## Usage Instructions
How to customize and use the template

## Template Content
[Actual template content here]

## Customization Notes
Areas that typically need modification
```

## AI Training Considerations

When creating content for AI agent training:

### Be Explicit
- Clearly state assumptions and prerequisites
- Explain reasoning behind recommendations
- Provide context for when guidance applies

### Include Examples
- Use realistic scenarios and examples
- Show both successful and unsuccessful approaches
- Provide sample outputs and deliverables

### Structure for Retrieval
- Use consistent formatting and structure
- Include relevant keywords naturally
- Cross-reference related content

### Practical Focus
- Emphasize actionable guidance over theory
- Include decision frameworks and criteria
- Provide alternatives for different contexts

## Review Process

1. **Self-Review**: Ensure content meets guidelines and standards
2. **Metadata Check**: Verify all required metadata is complete
3. **Link Validation**: Test all internal and external links
4. **AI Training Review**: Consider how AI agents will use the content

## Maintenance

- Update `last_updated` field when making changes
- Review and update content annually or when significant changes occur
- Archive outdated content rather than deleting
- Maintain backward compatibility for existing references

## Questions and Support

For questions about contributing to the knowledge base, create an issue in the repository or contact the maintainers.