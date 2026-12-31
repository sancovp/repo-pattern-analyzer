# Repo Pattern Analyzer

> Automated Pattern Discovery and Course Generation for Compound Intelligence Systems

[![Part of STARSYSTEM](https://img.shields.io/badge/Part%20of-STARSYSTEM-blue)](https://github.com/sancovp/starsystem-metarepo)
[![Status: Coming Soon](https://img.shields.io/badge/Status-Coming%20Soon-yellow)](https://github.com/sancovp/repo-pattern-analyzer)

**Repo Pattern Analyzer** discovers architectural patterns in codebases and generates automated teaching content.

## The Vision

This agent enables fully automated course generation from compound intelligence systems:

1. Analyze target repository with Context-Alignment
2. Extract architectural patterns and design decisions
3. Generate pattern documentation with examples
4. Create structured course curriculum
5. Output ready for Content Automation MCP
6. Automated video course production
7. Publish to YouTube with templates

## The Pattern

**Problem:** Teaching patterns manually doesn't scale

**Pattern:**
```
Analysis → Discovery → Documentation → Course → Video
    ↓          ↓            ↓           ↓        ↓
Automated  Automated    Automated   Automated  Automated

Pattern discovery becomes course generation.
The system teaches itself.
```

**Why this works:**
- Compound intelligence systems have discoverable patterns
- Patterns can be extracted automatically
- Documentation can be generated from patterns
- Courses are structured pattern explanations
- Videos are automated from courses

## Installation

It can't be installed: this repository holds its description and no program yet.

### Claude Code Setup

```json
{
  "mcpServers": {
    "repo-pattern-analyzer": {
      "command": "pattern-analyzer-server",
      "env": {
        "CONTEXT_ALIGNMENT_URI": "bolt://localhost:7687"
      }
    }
  }
}
```

## Core Tools

### Pattern Discovery
- `analyze_repository(repo_url)` - Deep codebase analysis
- `extract_patterns(analysis)` - Identify architectural patterns
- `document_patterns(patterns)` - Generate documentation
- `create_examples(patterns)` - Generate working examples

### Course Generation
- `generate_course_outline(patterns)` - Create curriculum structure
- `create_lesson_content(pattern)` - Generate lesson materials
- `add_exercises(lesson)` - Create practice exercises
- `format_for_video(course)` - Prepare for video production

### Integration
- `analyze_starsystem_repo(repo_name)` - Analyze STARSYSTEM MCP
- `generate_mcp_course(repo_name)` - Full course for any MCP
- `export_to_content_automation(course)` - Ready for video pipeline

## The Automation Flow

```python
# This becomes one command:
pattern_analyzer.generate_automated_course(
    repo_url="https://github.com/sancovp/starlog-mcp",
    course_type="beginner",
    output_path="courses/starlog_course/"
)

# Internally does:
# 1. Clone and analyze repository
# 2. Extract architectural patterns
# 3. Document patterns with examples
# 4. Generate course curriculum
# 5. Create lesson materials
# 6. Format for video production
# 7. Export to Content Automation MCP
```

## Use Cases

### Automated Course Generation
Analyze any STARSYSTEM MCP and generate complete course automatically.

### Pattern Library Building
Extract and document reusable patterns across all repositories.

### Example Generation
Create working examples demonstrating each pattern.

### Meta-Course Creation
Generate "how to use this system" master course content.

## Architecture

```
repo-pattern-analyzer/
├── analyzer.py (Repository analysis)
├── pattern_extractor.py (Pattern discovery)
├── documentation_generator.py (Pattern docs)
├── course_builder.py (Curriculum generation)
├── example_creator.py (Working examples)
└── integrations/
    ├── context_alignment.py (Deep analysis)
    ├── content_automation.py (Video pipeline)
    └── starsystem.py (MCP integration)
```

## Integration

### With Context-Alignment
Uses deep AST analysis for complete pattern understanding.

### With Content Automation MCP
Exports course content ready for automated video production.

### With STARSYSTEM
Analyzes all ecosystem MCPs for pattern documentation.

## The Three-Tier Model

### Free Tier
- Automated course videos on YouTube
- Generated from STARSYSTEM repos
- Pattern explanations and examples

### Paid Tier
- Pattern analyzer access for YOUR repos
- Custom course generation
- Private pattern library

### Master Tier
- "How to build this system" meta-course
- Full compound intelligence methodology
- Pattern-driven development training

## The Philosophy

Manual course creation doesn't scale. Pattern discovery and automated course generation does.

The system that can analyze itself can also teach itself.

**Discovery is teaching. Teaching is discovery.**

---

*Part of [STARSYSTEM](https://github.com/sancovp/starsystem-metarepo) - Isaac's compound intelligence ecosystem*