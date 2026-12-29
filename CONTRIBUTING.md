# Contributing

Thanks for helping with **N3** Voice, **N3** Mail or the website. One person maintains these projects, so a clear report often helps more than a large pull request.

## Report a bug

Search the open issues first. If yours is new, open a bug report in the repository of the app and include

- the app version, from **Settings**
- your operating system
- the steps that lead to the problem
- what you expected and what happened

Use made-up text and addresses. Never attach recordings, transcripts, email, passwords or tokens.

Report security problems privately, as [SECURITY.md](SECURITY.md) describes.

## Suggest a feature

Open a feature request and describe what you are trying to do. Please wait for an answer before you write code for it.

## Send a pull request

Small fixes are welcome without an issue. For anything larger, agree on the approach in an issue first.

1. Solve one problem per pull request. Leave unrelated cleanup out.
2. Add or update a test that fails without your change.
3. Update the documentation if people will notice the change.
4. Run the checks that the repository’s README or BUILD.md lists.
5. Describe what you changed, how you checked it and what you could not check. Add before and after screenshots for visible changes.

You may use AI tools. Say so in the pull request, and only submit code you understand and have tested.

## What will not be merged

- Telemetry, or anything that sends audio, text or mail somewhere without the user choosing it
- Changes that weaken a security or privacy check to make something work
- Dependencies without a clear need

## Where the code is

| Project | Code | License |
| --- | --- | --- |
| **N3** Voice | [PrivateFlow](https://github.com/DemonicPsychoII/PrivateFlow), under its former name | MIT |
| **N3** Mail | Private while it is being tested | GPL-3.0-only |
| Website | [n3tools.github.io](https://github.com/N3Tools/n3tools.github.io) | See the repository |

Your contribution is licensed under the license of the repository you send it to.
