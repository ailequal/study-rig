# study-rig

`study-rig` is a template for a local study kit for a certification exam. You copy it, describe your exam, and write your notes and practice questions in Markdown. It gives you an application to study with, and checks that keep the content consistent.

It works for any exam with an outline and multiple-choice questions: cloud and IT certifications, and exams outside IT such as a language certificate, a driving theory test, or a professional license.

The template holds no content of a real exam. It ships a small sample certification about Git, so you can try every part before you write a line.

> **AI usage disclosure**: This codebase was written with LLM-based tools. It is reviewed and tested, but bugs and odd patterns are possible. Review before relying on it in production.

## What you get

- **A study application** that runs on your computer:
  - Quizzes with explanations, and a timed exam simulation.
  - Flashcards on a spaced schedule.
  - Short recaps per topic.
  - Ordering puzzles, find the bug, matching pairs, and timed quick pick rounds.
  - A progress map of the exam outline, stats, and study paths.
- **Content in plain Markdown**, in one folder: theory files, question banks, and exercises. It reads well in any Markdown viewer, and it is yours.
- **One file that describes the exam**, `content/certification.yaml`: its name, the levels of its outline, the size, time, and pass mark of the exam.
- **Checks** that report every broken rule with its file and line: a missing field, a link to nowhere, an outline item without theory.
- **Review material built from your content**: cheatsheets and a coverage report as files, and the flashcards of the application.
- **Commands to start a kit**: `just init`, `just new-topic`, `just new-bank`.
- **Four skills for Claude Code**, all optional: a Socratic tutor, and three that help write and verify content.

Everything runs in containers on your computer. Your progress stays in a local file, and the application sends nothing anywhere. Three optional tools do reach the network, and only when you run them: `just check-links` fetches the reference addresses of your content, `just deps-check` asks the package registries for newer versions, and the skills send the content they read to Claude, through your own account.

## Requirements

| Tool                                                      | Version                                                                  |
| --------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Docker](https://docs.docker.com/get-started/get-docker/) | A current version, with Compose. Several GB of disk space for the images |
| [`just`](https://just.systems/man/en/packages.html)       | 1.55 or later                                                            |
| [Git](https://git-scm.com/downloads)                      | Any current version                                                      |

It is built for Linux (x64) and macOS (Apple silicon), and tested on macOS. Other systems that run Docker may work, and are not tested. No Node.js is needed on your computer: every command runs in a container.

You type the commands in a terminal, in the folder of the kit.

On Linux with Docker Engine, the containers write to the folder of the kit as the user with ID 1000, the usual ID of the first user of a computer. With another ID, see [Troubleshooting](docs/troubleshooting.md#permission-denied-on-linux).

## Try the sample

```bash
git clone https://github.com/ailequal/study-rig.git study-rig
cd study-rig
just demo
```

The first run builds an image, which takes a few minutes. Then open <http://localhost:3001>: the application with the sample certification, "Git Essentials (sample exam)". The demo keeps its progress in memory, and it is gone when the demo stops.

Stop it with `just down`.

## Start your own kit

1. On the [page of `study-rig` on GitHub](https://github.com/ailequal/study-rig), choose **Use this template** and create a repository named after your exam, such as `my-exam-study-rig`. Clone it.
2. Create the starting files:

   ```bash
   just init
   ```

3. Describe your exam in `content/certification.yaml`, and write its outline in `content/exam/outline.md`.
4. Add a theory file, and write questions in `content/questions/questions.md`:

   ```bash
   just new-topic general/my-topic "My topic"
   ```

5. Build, check, and start:

   ```bash
   just format
   just content-build
   just check-content
   just up
   ```

Open <http://localhost:3000>. These four commands are the routine after every change to the content. In a kit without a certification, the application shows a welcome page that says how to start.

[The tutorial](docs/tutorial.md) walks through all of this with a small example, in about twenty minutes.

## Documentation

| To                                                  | Read                                                                  |
| --------------------------------------------------- | --------------------------------------------------------------------- |
| Build a first small kit, step by step               | [Tutorial](docs/tutorial.md)                                          |
| Build the kit of a real exam                        | [Create a certification](docs/create-a-certification.md)              |
| Look up a key of `certification.yaml`               | [The certification file](docs/certification-file.md)                  |
| Look up a format, or a message of a check           | [Content formats](docs/content-formats.md)                            |
| Know what you may put in a kit                      | [Content and copyright](docs/content-and-copyright.md)                |
| Look up a command, back up progress, run two kits   | [Commands](docs/commands.md)                                          |
| Understand how the application schedules and scores | [The study model](docs/study-model.md)                                |
| Use the tutor and the authoring skills              | [Skills](docs/skills.md)                                              |
| Take a newer version of the template                | [Updating](docs/updating.md)                                          |
| Fix a problem                                       | [Troubleshooting](docs/troubleshooting.md)                            |
| Look up a word                                      | [Glossary](docs/glossary.md)                                          |
| Change the template itself                          | [Architecture](docs/architecture.md), [Contributing](CONTRIBUTING.md) |

## What is in the repository

```text
content/            Your certification. Empty in the template
examples/sample/    The sample certification, used by the demo and the tests
templates/          The starting files that the commands copy into content/
apps/web/           The study application
packages/content/   The toolkit: parsers, checks, and generators of the content
docs/               This documentation
.claude/skills/     The skills for Claude Code
data/               Your study progress. Git ignores it
justfile            Every command. Run `just` to list them
```

In a kit, your work is in `content/`. Everything else belongs to the template, so a newer version of it merges without touching your work. The one other file you may want to change is this `README.md`, to describe your kit.

## Limits

- **One certification per kit.** For a second exam, make a second copy. Two kits run side by side.
- **One learner per kit.** The application has no accounts, and it listens on your own computer only.
- **Multiple-choice questions.** A question has one, two, or three right options. There are no free-text answers and no hands-on labs.
- **You write the content.** The template checks formats and consistency. Whether a fact is right, and whether you may share a text, stays with you.
- **English interface.** Your content can be in any language. A few fixed texts that the toolkit reads stay in English: four section headings of a theory file, the field names of an answer block, the line `<summary>Answer</summary>`, and the markers `(Select TWO.)` and `(Select THREE.)`. [Content formats](docs/content-formats.md) lists them.
- **A fixed exam size.** The exam simulation has a fixed number of questions and a fixed time. For an exam that adapts its length, choose typical values.
- **Not official.** `study-rig` is not affiliated with the owner of any exam.

## License

The template is under the [MIT license](LICENSE): the code, the documentation, and the sample certification.

Two parts come from other projects, both under the MIT license. The components in `apps/web/src/components/ui/` are adapted from [shadcn/ui](https://ui.shadcn.com/). The questioning method of the tutor skill follows the `socratic-quiz` skill of [pchalasani/claude-code-tools](https://github.com/pchalasani/claude-code-tools), whose license is in `.claude/skills/tutor/LICENSE-socratic-quiz.md`.

The license does not cover the content of a kit. What you write in `content/` is yours, under the license you choose in `content/LICENSE`. See [Content and copyright](docs/content-and-copyright.md).
