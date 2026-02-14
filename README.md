# Remind Me!

Remind Me is an interactive indexing and cursor tool for navigating a local, personal knowledge base of Markdown files to keep notes close at hand, and to rapidly allow fetching code examples and solutions. The intention is to make note-taking part of the solution you ultimately build, and not just a matter of study, to limit how often you need to repeat effort or study, and to allow for faster iteration using known, trusted solutions in lieu of vibe-coding.

## Limitations 

- Assumes and soft-requires that your knowledge base directory, as well as the files themselves, follow the pattern indicated in [format.md](./format.md). If you have a separate format you would like to use, please do not file an issue. Instead, you are welcome to fork this repo, under its MIT License.
- Though not strictly required, this author wrote this primarily for his own usage, which relies heavily on the [Obsidian](https://obsidian.md/) Markdown Editor. You are perfectly welcome to use whichever editor is most indicated by your own workflow, however be aware that some assumptions may be taken during runtime that do not match your pattern. To understand more about what that means, please continue to [Usage](#usage).

## Usage

Remind Me relies on an opinionated structure to both your Markdown files and the directories that hold them, with the idea being to organize by `Disipline/Subject/Specific/`, followed by selecting one of, at time of writing, three Markdown file options:

### `index.md`

Covering broad knowledge and concepts to the specific subject within the disipline (though both `Discipline` and `Subject` should ideally also have each of these files for context and completeness of information).

### `Quick Reference.md`

Information that you expect to want at hand, such as flags for a terminal tool, solutions in an IaC tool's DSL, or implementations of a software pattern.

### `Questions.md`

Notetaking following an interrogative method modeled after Scholastic Dialectics. The idea here is to ask a question, object to it, rebut it, and finally synthesize your interpretation. In solution-oriented fields such as engineering, this tool's primary use case, the idea is to ask the question how to accomplish a task, propose a solution, object with instances in which the solution will not work, rebut with additional context where appropriate, and finally synthesize your conclusion in your own words.

### Using the Tool

After you've filled your knowledge base, installed the tool and all dependencies, set your knowledge base location, and added Remind Me to `$PATH` if you're manually installing, you are ready to use it. To get started, simply type
```shell
user % rmdme
```

Remind Me then uses `fzf` combo-box autocompletion to **allow you to tree through your notes, quickly drilling down to the information you want, and print that information to the terminal**.

In addition to quickly surfacing knowledge and context, the tool also allows the use of the `copy` flag to indicate that **the tool should, instead of printing to the terminal, separate out the code block within tic marks and apply it to the clipboard**. Since this tool remains first and foremost a knowledge base navigator, note that the code blocks can have comments explaining to any level of detail desired, with these comments removed if the block is copied to the clipboard.

## Flags

Remind Me supports the following flags, which allow for increased structure and focus during your work:

### `set`

By default, Remind Me begins its treeing operation at the root of the knowledge base you have set for it. The `set` flag instead allows you to tree to the desired depth and press enter, at which point all subsequent completions will start at that level of depth until the `unset` flag is used.

### `unset`

Returns Remind Me to the default of treeing at your knowledge base's root.

### `focus`

Remind Me's file structure is meant to be such that you have general knowledge that gets more domain-specific as you drill down from directory, to file, to heading. 

In some cases, such as within computer programming, your notes may include multiple methods for solving Infrastructure as Code problems. For example, within the file 

```markdown
`Infrastructure as Code/Quick Reference.md`
``` 

you do not necessarily need to have headers for 
- `Provision servers in AWS with CloudFormation`
- `Provision servers in AWS with Pulumi`
- `Provision servers in AWS with Terraform`

Instead, an easier to scale structure may be 

```markdown
`Infrastructure as Code/Quick Reference.md`
# AWS
## Provision servers
```
with all following H3 headers then detailing how to provision AWS servers using 
- ### CloudFormation 
- ### Pulumi
- ### Terraform

What the focus flag allows you to do is tree down as far as 

```markdown
`Infrastructure as Code/Quick Reference.md`
# AWS
```

At which point the combo-box will skip all H2s, and select a distinct grouping of H3s that present on the page, like `### Terraform`. The next time you type `rmdme`, the tool will operate under the assumption that you are focusing on Infrastructure as Code, with AWS as your provider, using Terraform as your provisioning tool. The combo-box will then look something like this:

```shell
Provision Servers
Provision NAT
Provision Load Balancer
...
```

And in doing so, will keep the implementations on which you want to focus close at hand, as you have defined what you are working on as opposed to needing to navigate your entire knowledge base each time.

### `down`

As in, "heads down!"

The `down` flag is mostly identical to the `focus` flag. The difference is that the `focus` flag will, by default, still give you then entire text of a given H3 item, meaning that treeing and pressing enter without the `copy` flag will still print your summary, and your (possibly) heavily commented code block.

If you instead set `down`, `copy` is inferred. Heads down mode then is useful if you want to use Remind Me not as a reminder, but as a bank of previously solved, trusted solutions that you want to quickly add to your clipboard so that you can rapidly template work on something you know well, as opposed to either using AI autocompletion, copying/pasting/generalizing from previously solved work, or writing from scratch.

## Repository Structure

- `rmdme`: A shell wrapper accessed from your terminal, using `fzf` to provide combo-box completion as you use the tool to traverse directories and parse files.
- `rmdme.py`: performs the parsing of Markdown files, extraction of text from target header to the start of the end header, and the sanitization of code blocks for attaching to clipboard.
- `format.md`: Indicates how knowledge base directories and Markdown files should be structured.
- `state.json`: Tracks the current state of the tool, in terms of which knowledge it is processing, whether it is starting at the root or has been set or focused somewhere, and whether or not it is in normal vs. heads down mode.
- `README`: Usage documentation.
- `LICENSE`: Any and all usage of this work is covered under the MIT License.

## Contributing

At time of writing, this project is open-source in the sense that all code is available to you and you are welcome to use it, fork it, or otherwise adapt it to your needs, all under its MIT License. However, contributions are not open at this time and only a single author is maintaining the repository. Please open an issue if you find a bug or if there is a feature you'd like to see, though improvement in both cases is dependent on my full-time work schedule.

## Future

Some planned future work, with no planned eta at this time:

- `Vim Integration`: Allowing you to use the Vim interpreter to copy solutions to whichever register you choose.
- `Wiki Generation`: Though this will definitely take place in another repository, part of the inspiration to use Markdown as a source format is its structure and status as a superset of HTML. Essentially, in addition to keeping your knowledge base at-hand in your terminal, this tool will allow you to consume Markdown files and produce either static HTML or server-side rendered web content, published to whichever hosting solution you choose.
- `GitHub Actions`: The next step after `Wiki Generation` is to package it as a reusable GitHub action, essentially allowing you to use GitHub as source control for your knowledge base, commit and merge changes, and have all affected pages in your personal wiki update automatically. This would necessarily require either an exclusion option, or better yet, require you to explicitly list which directories you want to include in the auto-publish, so that you are able to use the tool for personal notes without fearing their being published by accident.
- `Obsidian Plugin`: Given this tool was originally designed to be used in conjunction with Obsidian, where the actual writing and construction of the knowledge base that inspired this takes place, it makes sense to create plugins that help to automate the construction of information following the opinionated-structure that drives the knowledge base's usability.
- `Consumption By AI`: In spite of the fact that this tool was made explicitly to provide an alternative to vibe-coding and heavy reliance on copy-pasting, as well as to encourage learning and understanding the solutions you adopt, it does make sense that a structured knowledge base can be very useful with AI as an interface. The idea behind this is twofold: since the only things that go into a knowledge base you construct are ostensibly things you have learned and understand, the vibe-coding pitfall of shipping an unready solution is less-likely to occur. Additionally, leveraging Obdisian's deep-linking feature can allow you to essentially create pathways from a high concept and interrogated question, to the theory behind a preferred answer, to a solution that is chained together from battle-tested code, all taking place within a narrow-enough scope that it can take place with smaller, less-environmentally intensive models where you need not worry that your production code is being consumed by or training other models.
