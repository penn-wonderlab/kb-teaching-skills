# Knowledge Building Teaching Skills for Claude

Claude Skills for teachers using Knowledge Building pedagogy. Each skill helps with a different aspect of lesson planning and facilitation.

## Installation

1. Go to **Settings > Capabilities > Skills** in Claude
2. Click **Upload skill**
3. Upload a zip of any skill folder (e.g., zip the `problem-design` folder and upload)

Or install via Claude Code:
```bash
/plugin add /path/to/kb-skills/skills/problem-design
```

## Available Skills

### Lesson Planning
| Skill | What it does |
|-------|--------------|
| [problem-design](skills/problem-design) | Design engaging problems and inquiry questions |
| [framing](skills/framing) | Connect learning to real-world stakes |
| [lesson-launch](skills/lesson-launch) | Plan hooks and engaging openers |
| [standards-alignment](skills/standards-alignment) | Map lessons to curriculum standards |

### Know Your Students
| Skill | What it does |
|-------|--------------|
| [student-worlds](skills/student-worlds) | Connect to student interests and backgrounds |
| [prior-knowledge](skills/prior-knowledge) | Diagnose what students already know |
| [local-context](skills/local-context) | Connect to community and place |

### Support All Learners
| Skill | What it does |
|-------|--------------|
| [differentiation](skills/differentiation) | Support diverse learners |
| [discourse](skills/discourse) | Facilitate better discussions |

### Assessment & Reflection
| Skill | What it does |
|-------|--------------|
| [formative-assessment](skills/formative-assessment) | Check for understanding |
| [epistemic-assessment](skills/epistemic-assessment) | Assess quality of thinking |
| [lesson-reflection](skills/lesson-reflection) | Improve through reflection |

## Example Prompts

Once installed, these skills auto-invoke. Try:

- "Help me make my fractions unit more engaging"
- "How do I start my lesson on the Civil War in a way that hooks students?"
- "My students seem bored—how can I connect this to their lives?"
- "I have ELLs and students with IEPs—how do I differentiate?"
- "That lesson bombed. Help me figure out what went wrong."

## Theoretical Foundations

These skills are grounded in:

- **Knowledge Building** (Scardamalia & Bereiter) — Students as knowledge creators
- **Funds of Knowledge** (Moll, González) — Building on what students bring
- **Expansive Framing** (Engle) — Connecting to larger conversations
- **Responsive Teaching** (van Es, Sherin) — Attending to student thinking

## Structure

```
kb-skills/
├── README.md
└── skills/
    ├── problem-design/
    │   ├── SKILL.md
    │   └── patterns/
    │       └── all-subjects.md
    ├── student-worlds/
    │   └── SKILL.md
    ├── framing/
    │   └── SKILL.md
    └── ... (9 more skills)
```

Each skill folder can be zipped and uploaded independently.

## License

MIT
