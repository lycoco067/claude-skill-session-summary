# Claude Code Session Summary Skill

A Claude Code skill that automatically analyzes conversation sessions and generates structured meeting notes in Markdown format.

## Features

- **Auto Analysis**: Extracts confirmed features, decisions, and discussion points from conversations
- **Structured Output**: Generates organized sections (Confirmed Features, Key Decisions, Discussion Summary, Next Steps)
- **Auto Save**: Saves to `claudedocs/meetings/YYMMDD_meeting.md` automatically
- **Append Mode**: Add content to existing files with `/sum filename`

## Installation

### Option 1: Copy to your Claude Code skills folder

```bash
# Create skills directory if it doesn't exist
mkdir -p ~/.claude/skills/sum

# Download SKILL.md
curl -o ~/.claude/skills/sum/SKILL.md https://raw.githubusercontent.com/lycoco067/claude-skill-session-summary/main/SKILL.md
```

### Option 2: Clone the repository

```bash
git clone https://github.com/lycoco067/claude-skill-session-summary.git
cp -r claude-skill-session-summary ~/.claude/skills/sum
```

## Usage

```bash
/sum                    # Generate new meeting notes (today's date)
/sum 260302_meeting     # Append to existing file
```

### Trigger Keywords

- `/sum`, `/summary`
- `회의 요약` (Korean: "meeting summary")
- `세션 요약` (Korean: "session summary")
- `결정사항 정리` (Korean: "organize decisions")

## Output Example

```markdown
# Session Summary - 2026.03.04

## Confirmed Features
- [ ] Streak system implementation
- [ ] XP reward logic

## Key Decisions
1. **Streak Count**: Reset at midnight
2. **XP Calculation**: 10 XP per correct answer

## Discussion Summary
### Authentication Flow
- Decided to use JWT tokens
- Session timeout set to 24 hours

## Next Steps
- [ ] Write test cases
- [ ] Deploy to staging

---
*Generated at: 2026-03-04 14:30*
```

## Configuration

The skill uses these allowed tools:
- `Read` - Read existing files
- `Write` - Create/update meeting notes
- `Bash` - Create directories
- `Glob` - Find existing files

## File Structure

```
~/.claude/skills/sum/
└── SKILL.md          # Skill definition and instructions
```

Output files are saved to:
```
your-project/
└── claudedocs/
    └── meetings/
        ├── 260301_meeting.md
        ├── 260302_meeting.md
        └── 260302_meeting_2.md  # Multiple sessions same day
```

## License

MIT License

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
