# Knowledge Base Metadata System

This document defines the metadata structure and tagging system for organizing content in the GRACE knowledge base.

## Content Categories

### Primary Categories
- `foundations` - Core concepts and frameworks
- `program-design` - Strategic planning and structure
- `champion-enablement` - Training and skill development
- `tools-processes` - Implementation resources
- `metrics-measurement` - Success tracking and KPIs
- `case-studies` - Real-world examples
- `templates` - Ready-to-use materials
- `community` - Collaboration and networking

### Content Types
- `concept` - Foundational knowledge and principles
- `guide` - Step-by-step implementation instructions
- `template` - Ready-to-use document or resource
- `case-study` - Real-world example or story
- `checklist` - Actionable items and verification steps
- `reference` - Quick lookup information
- `tool-review` - Security tool evaluation and guidance

### Target Audience
- `executives` - C-level and senior leadership
- `security-teams` - Security professionals and teams
- `development-teams` - Software engineers and architects
- `program-managers` - Security champions program managers
- `champions` - Individual security champions
- `new-champions` - Newly appointed security champions

### Complexity Level
- `beginner` - Basic concepts, no prior security knowledge assumed
- `intermediate` - Some security knowledge helpful
- `advanced` - Deep security expertise required
- `expert` - Specialized knowledge for security professionals

### Industry Focus
- `general` - Applicable across industries
- `fintech` - Financial services specific
- `healthcare` - Healthcare and medical device specific
- `enterprise` - Large enterprise organizations
- `startup` - Small and growing companies
- `saas` - Software-as-a-Service companies

## Metadata Format

Each content file should include frontmatter with the following structure:

```yaml
---
title: "Content Title"
category: "primary-category"
content_type: "content-type"
audience: ["target-audience-1", "target-audience-2"]
complexity: "complexity-level"
industry: ["industry-1", "industry-2"]
tags: ["tag1", "tag2", "tag3"]
last_updated: "YYYY-MM-DD"
contributors: ["Author Name"]
ai_training_priority: "high|medium|low"
related_content: ["file1.md", "file2.md"]
---
```

## AI Training Tags

Special tags to help AI agents understand content relevance:

- `ai-foundational` - Essential knowledge for AI agent training
- `ai-practical` - Immediately actionable guidance
- `ai-contextual` - Background information for better responses
- `ai-examples` - Concrete examples for AI to reference
- `ai-templates` - Content AI can adapt and customize

## Search and Discovery

Content can be discovered through:
1. Directory structure navigation
2. Metadata tag filtering
3. Full-text search
4. Related content links
5. AI agent semantic understanding

## Content Relationships

Use the `related_content` field to create knowledge graphs and help AI agents understand content connections and dependencies.