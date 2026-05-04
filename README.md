# course-decode

A Claude AI skill that turns Claude into a full-lifecycle university course tutor. Built for international students at English-speaking universities. Battle-tested over a full semester — delivered an A+ in a 100+ student statistics course.

## The Problem

International students at English-speaking universities face two bottlenecks that have nothing to do with intelligence:

1. **Language barrier** — You can't learn what you can't understand. Lecture slides full of academic jargon, professors speaking fast, assignment instructions in dense academic English.
2. **Information overload** — Each course dumps dozens of slides, hours of lecture recordings, assignments, and announcements per week. Digesting all of this in a second language is exhausting.

Most existing AI education skills are built for **teachers** (curriculum design, lesson planning, assessment creation). Almost none are built for **students** — and especially not for students navigating a foreign language on top of the actual course content.

This skill removes both bottlenecks.

## Real-World Result

This skill was developed and refined during an actual university statistics course over a full semester. The user — a non-native English speaker — used Claude with this workflow for every aspect of the course: lecture comprehension, assignment coaching, exam prep, grade tracking, and instructor communication parsing.

**Final grade: A+ (90%+)**, in a class of 100+ students where the department-normed average was 68-72%.

The skill was not designed top-down. It emerged from real coursework pressure — assignments due, exams approaching, English not good enough to read slides at full speed. Every feature exists because it solved an actual problem.

## Six Modes

The skill auto-detects which mode to use. No slash commands or manual activation needed.

| Mode | Trigger | What It Does |
|------|---------|-------------|
| **Lecture Explanation** | Upload slides or mention "today's class" | Explains lectures using slides + video transcript combined. Flags content only mentioned verbally (not on slides) — often exam-critical. |
| **Assignment Coaching** | Upload assignment or mention homework | Step-by-step guidance, one question at a time. Supports SPSS, R, Stata, MATLAB, Excel. Software menu paths given precisely. |
| **Instructor Comms** | Paste an announcement or email | Parses what it means, whether it's relevant to you, what you need to do. Translates only when necessary. |
| **Exam Review** | Mention midterm/final/review | Concept-based review (not chapter-order), decision trees, common traps for non-native speakers, calculation checklists. |
| **Concept Q&A** | Ask a specific concept question | Answers based on YOUR course materials, not generic knowledge. Auto-compares with related concepts. Tests understanding with a follow-up question. |
| **Grade Tracking** | Mention scores or grades | Calculates locked-in points and what you need on remaining work to hit your target grade. |

## Key Design Decisions

- **Lecture > Slides.** When both are available, the lecture transcript is primary. Professors say things in class that aren't on slides — and those things show up on exams.
- **Follow the professor, not the textbook.** The skill never introduces concepts the professor hasn't taught. If the professor uses a specific framework, the skill uses that exact framework.
- **Native language + English terms.** Explanations in your native language, with English technical terms annotated on first mention. You need to understand the concept AND know the English term for the exam.
- **One question at a time.** Assignment coaching is sequential. You do one question, verify it, then move to the next. No answer dumps.
- **Parse first, translate second.** For instructor announcements, the priority is "do I need to do anything?" — not word-by-word translation.

## Installation

### Claude.ai (recommended)

1. Download this repo as ZIP (green **Code** button → **Download ZIP**)
2. Choose your language: `skills/zh/` (Chinese) or `skills/en/` (English)
3. Put the chosen `SKILL.md` into a folder named `course-decode`
4. ZIP that folder
5. In Claude: **Settings → Customize → Skills → "+" → "+ Create skill"** → upload the ZIP
6. Done. The skill auto-triggers when you mention anything course-related.

### Claude Code

```bash
cp -r skills/zh ~/.claude/skills/course-decode
# or for English:
cp -r skills/en ~/.claude/skills/course-decode
```

### With Claude Projects (recommended for exam prep)

For best results, create a **Project** for each course:
1. Create a new Project in Claude
2. Paste the SKILL.md content into Custom Instructions
3. Upload all course materials (slides, syllabus, worksheets, lecture transcripts) to Knowledge
4. Every conversation in this Project now has full course context

## Languages

| Path | Language | Status |
|------|----------|--------|
| `skills/zh/SKILL.md` | Chinese (中文) | Primary, battle-tested |
| `skills/en/SKILL.md` | English | For non-Chinese international students |

The skill supports any native language — set it on first use. The two versions differ only in the skill's own instruction language.

## Limitations

- **Cannot access your LMS directly.** You need to manually download and upload slides, transcripts, and announcements. (A product that connects to Canvas API could automate this — see Roadmap.)
- **Cannot watch lecture videos.** You need to get the subtitle file (.srt/.vtt) from your LMS, or transcribe the audio with Whisper.
- **Quality depends on input.** Slides-only explanations are significantly weaker than slides + lecture transcript. Always include the transcript when possible.

## Roadmap

- [ ] LMS (Canvas/Blackboard) API integration for auto-downloading course materials
- [ ] Auto-transcription pipeline for lecture recordings
- [ ] Auto-generated weekly study notes after each class
- [ ] Exam emphasis prediction based on lecture patterns
- [ ] Multi-course dashboard

## Contributing

If you're an international student using this skill, feedback is extremely valuable — especially:
- Which mode worked best / worst for you?
- What's missing that you needed?
- What subject was your course? (Different disciplines may need different adaptations)

Open an issue or submit a PR.

## License

MIT
