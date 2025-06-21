In the following work, different tools for spell/grammar checking and linting LaTeX-files are analized for the purpose of integrating them into a CI pipeline. Various criteria like ease of installation and provided features are being considered. Also options on how to display a tool's analysis results are being researched.

# Spell Checking

## GNU Aspell
GNU Aspell is a Free and Open Source spell checker. It can either be used as a library or as an independent spell checker. Unlike Ispell, Aspell can also easily check documents in UTF-8 without having to use a special dictionary. Additionally Aspell is mindful of the current locale setting. Other advantages over Ispell include support for using multiple dictionaries at once and managing personal dictionaries when more than one Aspell process is open at once. ([GNU aspell](http://aspell.net/))
Example command: ``aspell -t -c example.tex``

Features:
* Multi-language check possible
* Retrieves a list of “unknown” words
* Use of additional custom dictionary
* Add config containing latex-commands (ignoring specific markdowns incl. parameters, cref, draw, path, ref, ..)
* A ’p’ skips over a parameter while a ’P’ doesn’t. An ’o’ will skip over an optional parameter, while an ’O’ doesn’t. The first letter on the list will apply to the first parameter, the second letter will apply to the second parameter etc

Issues/Inconvenience:
* No position of misspellings
  * Downside: in case of the word 'Hinwei' all occurrences of 'Hinwei' are listed, including the actually correct 'Hinweis'.
  * Solution: bash script
* Unable to handle line breaks within words: Start\\länge, Flug-\\länge, … 
  * Solution: bash script with ``sed``
* Detects a lot of "unknown" words e.g. UE, Start-\\länge, Flughöhe…
  * German and English are not very rich in terms of vocabulary
  * Solution: personal dictionary
* Checking for multiple languages is possible to some extent 
  * Passing the unknown words list of checking DE to another Aspell call, checking for EN.
  * Piping: ``cat dummy.tex | aspell --mode=tex --lang=de list | aspell --mode=tex --lang=en list``
* No feature to ignore specific latex-environments
  * Solution: ``sed`` replaces everything within verbatim with ‘#’

## TeXtidote
Textidote is a tool for checking spelling and grammar directly on LaTeX files ([link](https://sylvainhalle.github.io/textidote)).
The program removes markup from the file and sends it to the Language Tool library (LT), which performs a verification of both spelling and grammar in a dozen languages. What is unique to TeXtidote is that it keeps track of the relative position of words between the original and the "clean" text. This means that it can translate the messages from Language Tool back to their proper location directly in the source file. By default, TeXtidote produces an HTML report that shows the original sources, with all errors found by Language Tool highlighted at the correct location (License: GPL-3.0 license)
Example command: ``textidote --output html example.tex > report.html``

Features:
* Grammar checks
* Spelling errors (``--check en --firstlang de``)
* Style suggestions
* Sanity checks (e.g. making sure that every figure is referenced in the text, enforcing the correct capitalization of titles, etc. ) 
* HTML REPORT: 
  * HTML: report that highlights original LaTeX file
  * Plain: report to console
* Using additional custom dictionary
* Ignoring rules (``--ignore sh:001`` language tool rule ID)
* Ignoring environments (``--remove itemize``)
* Ignoring macros (e.g. ``--remove-macros foo`` for e.g. \foo, \foo{bar}, cref, path, frac, texttt)
* Replacing strings (before TeXtidote analyses file, accepts regular expressions e.g. /My./g)
* Including a sub-file (``--read-all``)
* Removing markup (figure, table, tabular, \cite, \ref)
* Using a configuration file (debatable – file name must be given also in config file)

Issues/Incoveniences:
* Not able to check for multiple languages
* Markings of non-sensible warnings in the html output
  * e.g. command texttt is set to be ignored (incl. parameters), the parameters are checked anyways
  * When checking UE1/Aufgabe/main.tex
![image](https://github.com/user-attachments/assets/64c7598b-2847-43ad-8604-58f9c9be76e1)


## Detex + diction/language tool
It is possible to use the detex tool to strip LaTeX commands. The resulting output ("clean" text) of detex can be analysed by the diction tool and suggest improvements. Putting it all together:
``detex file.tex | diction -bs``


## LTeX+ – Grammar/Spell Checker

*Update: the description concerns an outdated version of LTeX. The maintained version is now called [LTeX+](https://ltex-plus.github.io/ltex-plus/index.html)*

Facts:
LTEX provides offline grammar checking of various markup languages using LanguageTool (LT). LTEX can be used standalone as a command-line tool, as a language server using the Language Server Protocol (LSP), or directly in various editors using extensions ([link](https://valentjn.github.io/ltex/installation-usage.html)).

Advertised features:
* Supported markup languages: BibTEX, ConTEXt, LATEX, Markdown, Org, eStructuredText, R Sweave, XHTML
* Comes with everything included, no need to install Java or LanguageTool
* Offline checking: Does not upload anything to the internet
* Supports over 20 languages: English, French, German, Dutch, Chinese, Russian, etc.
* Replacement suggestions via quick fixes
* User dictionaries
* Multilingual support with babel commands or magic comments
* Possibility to use external LanguageTool servers
* Extensive documentation
* The difference to regular spell checkers is that LTeX, not only detects spelling errors, but also many grammar and stylistic errors. (e.g. This is an mistake.)

Interface features:
* Custom dictionary (no exernal file support – must be written directly into config)
* Hide false-positives for specific LT-rules using regex
* Disabled LT rules
* Latex.commands (ways to define how specific macros + arguments should be handled: ignore, dummy, default)
* Latex.environments (ignore environments)
* Pseudo-support for Multilingual LATEX Documents with the babel Package
  * ``\usepackage[LANGUAGE]{babel}``: Switches the language for the rest of the document.
  * ``\selectlanguage{LANGUAGE}``: Switches the language for the rest of the document.
  * ``\foreignlanguage{LANGUAGE}{TEXT}``: Switches the language for the contents TEXT of the last argument.
  * ``\begin{otherlanguage}{LANGUAGE}TEXT\end{otherlanguage}``: Switches the language for the contents TEXT of the environment.
* Other features, see https://valentjn.github.io/ltex/settings.html

Instructions:
* Package: (tar.gz /zip) with size 200 – 390 MB!
* bin/ltex-cli-plus (Linux, Mac) and bin\ltex-cli-plus.bat (Windows) to start LTeX CLI
* Command-Line Arguments
  * ``--client-configuration=<file>``: Use the client configuration stored in the JSON file <file>. The format is nested JSON objects (e.g., ``{"latex": {"commands": ...}}``). A flattened JSON object (``{"latex.commands": ...}``) is also allowed, and setting names may be prefixed by a top level named ltex (e.g., {"ltex.latex.commands": ...} is accepted as well).
https://valentjn.github.io/ltex/settings.html#ltexlatexenvironments
  * ``-h, --help``: Show help message and exit.
  * ``-V, --version``: Print version information as JSON to the standard output and exit. The format is a JSON object with "java" and "ltex-ls-plus" keys and string values. A key may be missing if no information about the corresponding version could be retrieved.
  * ``<path> <path>``: Required. Paths of files or directories to check. Directories are traversed recursively for supported file types. If - is given, standard input will be checked as plain text.

Exit Codes
* 0: LTEX CLI exited successfully and no grammar/spelling errors were found.
* 1: An exception was thrown during the execution of LTEX CLI.
* 2: An invalid command-line argument was supplied to LTEX CLI.
* 3: At least one grammar/spelling error was found.


Config file:
No external files for custom dictionary, disabled rules etc. (https://github.com/valentjn/ltex-ls/issues/157)
```
ltex.language: de-AT,
ltex.dictionary: {
"de-AT": ["java-Datei", "Compilezeitfehler", …]
"de-DE": ["java-Datei", "Compilezeitfehler", …]},
ltex.hiddenFalsePositives: {
"de-AT": ["{\"rule\": \"AUSTRIAN_GERMAN_SPELLER_RULE\",
\"sentence\":
\"(?:My\\\\w+|\\\\w+\\\\.\\\\S*\\\\b) | # words that contain ‘.’ e.g. String.format
\\\\d+(st|nd|rd|th)|\\\\w*Math.\\\\w+ | # words starting with ‘Math’ e.g. Math.ceil
\\\\w+.java | # words ending with ‘.java’ e.g. MyFirstProgram.java
\\\\b[a-z]\\\\w*[A-Z]\\\\w+\\\\b\" # words containing capital letter e.g. nOccurrences
}"]
},

ltex.disabledRules: {"de-AT": [ WAEHRUNGSANGABEN_KOMMA", "KOMMA_STATT_PUNKT"]},
ltex.latex.commands: {
	"\\label{}": "ignore",
	"\\cite{}": "dummy",
	"\\cite[]{}": "dummy",
	"\\texttt{}": "default"
},
ltex.latex.environments": {
	"verbatim": "ignore", "examplerun": "ignore", "myminipage": "ignore"
}
```

| Setting | + | - |
|------|-------------| --------------|
| Ignore whole command + arguments | <ul><li>Removes many english words</li></ul> | <ul><li>Grammar checker triggers often (missing parts of sentences)</li><li>Removes potential non-english-words</li></ul> |
| Dummy: ignore whole command + replace arguments with “Dummy32” | <ul><li>Removes many english words</li><li>Grammar checker does not trigger often, as sentence’s integrity is often preserved by dummy.</li></ul> | <ul><li>Potential incomprehensible suggestions</li><li>Removes potential non-english-words</li></ul> |
| Default: ignore whole command, but not arguments | <ul><li>Preserve potential non-english-words</li><li>Grammar checker does not trigger often, as sentence’s integrity is often preserved by dummy.</li></ul> | <ul><li>Spell checker triggers often because of many English words</li></ul> |

Example for potential confusing suggestions due to dummy-setting:
![image](https://github.com/user-attachments/assets/529b2821-c8b3-40ac-9ab1-18e4d5d5a216)

Incoveniences:
* No exernal file support for custom dicts, disabled rules etc.
* Pseudo-support of multi-language documents
* Long execution time
* Requires Java
* No nice output as html, just console output


# Linting

## ChkTeX ([link](https://ctan.org/pkg/chktex?lang=en ))
written by Jens T. Berger Thielemann in 2024. It is not a replacement for the built-in checker in LaTeX; however it catches some typographic errors LaTeX oversees. In other words, it is Lint for LaTeX.
**APPROVED**

### Advertised Features:
* Supports over 40 warnings. Warnings include
  * Commands terminated with space. Ignores “\tt”, etc.
  * Space in front of references instead of “˜”.
  * Forgetting to group parenthesis characters when sub-/superscripting.
  * Italic correction (“\/”) mistakes (double, missing, unnecessary).
  * Parenthesis and environment capital letter.
  * Math-mode on/off detection.
  * Quote checking, both wrong types (“"”) and wrong direction.
  * Recommends splitting three quotes in a row.
  * Searching for user patterns.
  * Displays comments.
  * Space in front of “\label” and similar commands.
  * Use of “x” instead of “$\times$” between numbers.
  * Multiple spaces in input which will be rendered as one space (or multiple spaces, where that is undesirable).
  * Warns about text which may be ignored.
  * Mathematical operators typeset as variables.
  * No space in front of/after parenthesis.
  * Demands a consistent quote style.
  * Punctuation inside inner math mode/outside display math mode.
  * Use of TeX primitives where LaTeX equivalents are available.
  * Space in front of footnotes.
  * Bogus characters following commands.
  * Ability to suppress warnings on a single line.
* The program also supports output formats suitable for further processing by editors or other programs, making errors easy to cycle through. For example, recent versions of AUCTEX (the Emacs mode) interface beautifully with ChkTeX.
* Supports “\input” command; both TEX and LATEX version.
* Pseudo-Spelling-Check using UserWarn (Lowercase-able List Variable) and UserWarnRegex (List Variable). However, only lists of specific words to check for and regex are supported. Due to the use of java variables, regex is not enough to define sensible expressions, except for the already defined default rule of section capitalization.
* Number of dashes for different cases definable (HyphDash, WordDash, NumDash). Also exceptions for specific words is possible (Birch–Swinnerton-Dyer).
* Excluding environments like verbatim, tikzpicture, … (VerbEnvir: Environments containing non-LATEX content of some kind, and there fore should not trigger any warnings.)
* Customizable abbreviations (1st. 2nd. 3rd. 4th., et al, etc., …) 
* Commands in front of which a page break is highly undesirable. (PostLink) e.g. \label,  \cite

**Warning Types**

| Warning Number | Message | Mode<br>(none – not displayed,<br> msg - message,<br> warning, error) |
|----|---------------------------------------------------------------|:------:|
| 1 | Command terminated with space. | warn |
| 2 | Non-breaking space (‘˜’) should have been used. | warn |
| 3 | You should enclose the previous parenthesis with ‘{}’. | warn |
| 4 | Italic correction (‘\/’) found in non-italic buffer. | warn |
| 5 | Italic correction (‘\/’) found more than once. | warn |
| 6 | No italic correction (‘\/’) found. | warn |
| 7 | Accent command ‘command’ needs use of ‘command’. | warn |
| 8 | Wrong length of dash may have been used. | warn |
| 9 | ‘%s’ expected, found ‘%s’. | warn |
| 10 | Solo ‘%s’ found. | warn |
| 11 | You should use ‘%s’ to achieve an ellipsis. | warn |
| 12 | Interword spacing (‘\ ’) should perhaps be used. | warn |
| 13 | Intersentence spacing (‘\@’) should perhaps be used. | warn |
| 14 | Could not find argument for command. | warn |
| 15 | No match found for ‘%s’. | warn |
| 16 | Mathmode still on at end of LaTeX file. | warn |
| 17 | Number of ‘character’ doesn’t match the number of ‘character’. | warn |
| 18 | You should use either “ or ” as an alternative to ‘"’. | warn |
| 19 | You should use "’" (ASCII 39) instead of "’" (ASCII 180). | warn |
| 20 | User-specified pattern found: %s. | warn |
| 21 | This command might not be intended (command syntax). | warn |
| 22 | Comment displayed. | none |
| 23 | Either ”\,’ or ’\,” will look better. | warn |
| 24 | Delete this space to maintain correct pagereferences. | warn |
| 25 | You might wish to put this between a pair of ‘{}’ | warn |
| 26 | You ought to remove spaces in front of punctuation. | warn |
| 27 | Could not execute LaTeX command. | warn |
| 28 | Don’t use \/ in front of small punctuation. | warn |
| 29 | $\times$ may look prettier here. | warn |
| 30 | Multiple spaces detected in output. | none |
| 31 | This text may be ignored. | warn |
| 32 | Use ‘ to begin quotation, not ’. | warn |
| 33 | Use ’ to end quotation, not ‘. | warn |
| 34 | Don’t mix quotes. | warn |
| 35 | You should perhaps use ‘cmd’ instead. | warn |
| 36 | You should put a space in front of/after parenthesis. | warn |
| 37 | You should avoid spaces in front of/after parenthesis. | warn |
| 38 | You should not use punctuation in front of/after quotes. | warn |
| 39 | Double space found. | warn |
| 40 | You should put punctuation outside inner/inside display math mode. | warn |
| 41 | You ought to not use primitive TeX in LaTeX code. | warn |
| 42 | You should remove spaces in front of ‘%s’ | warn |
| 43 | ‘%s’ is normally not followed by ‘%c’. | warn |
| 44 | User Regex: %s. | warn |
| 45 | Use \[ ... \] instead of $$ ... $$. | warn |
| 46 | Use \( ... \) instead of $ ... $. | none |
| 47 | ‘%s’ expected, found ‘%s’ (ConTeXt). | warn |
| 48 | Solo ‘%s’ found (ConTeXt). | warn |
| 49 | Expected math mode to be %s here. | warn |

Inconveniences:
* Setup:
  * Download + build source code: Requires texlive-latex-extra to be installed 
  * Upload built source code to repo: takes capacity (1.81 MB) and requires access permission to chktex/chktex, but faster

## Proselint ([link](https://github.com/amperser/proselint))
proselint calls itself a “A linter for prose” and is a command-line utility written in Python. This should allow you to use it on almost every operation system. (License: BSD-3-Clause license)<br>
**REJECTED --> 0.14.0 (on Apr 23, 2024)**

## CheckMyTex ([link](https://github.com/d-krupke/CheckMyTex))
A tool to comfortably check complex LaTeX documents, e.g., dissertations, for common errors.<br>
**REJECTED --> v0.10.5 (on Jun 12, 2023)**

## Texsquisite ([link](https://github.com/pmocz/texsquisite))
is an linter for LaTeX that auto-formats code and fixes common typesetting mistakes.<br>
**REJECTED --> 0.0.2 first patch (on Feb 20)**

## LaTeXBuddy ([link](https://github.com/LaTeXBuddy/LaTeXBuddy))
LaTeXBuddy is the checking tool for LaTeX, which combines the power of various other tools in one easy-to-use command-line tool with clear HTML output. Aspell, ChkTeX, LanguageTool, YaLafi etc. LaTeXBuddy is modular and Python-based.
* Runs on docker (needs to be built manually, at least 7 minutes)
* Installing with pip and gitlab package registry
* Requires modules scripts for each tool + links to tools like diction, chktex, language tool, etc in system’s PATH<br>
**REJECTED --> v0.5.0**

## LaTeXcheck — a linter for LaTeX documents (1.2.6) ([link](https://pypi.org/project/latexcheck/))
This is a console script version of a similarly designed [online LaTeX linter](https://www.dainiak.com/latexcheck/). The kind of errors that the program checks for are in the vein of [ChkTeX](https://ctan.org/pkg/chktex).
It is assumed that syntactic errors that lead to LATEX compilation failures (like unbalanced parentheses) have been eliminated prior to running the tool.<br>
Inconveniences (**REJECTED**): 
* No lines/cols or any position of errors.
* Supports only EN and RU.

## Useful github actions:
### chktex-action - j2kun/chktex-action@v2 ([link](https://github.com/j2kun/chktex-action))
* A linter is a program that checks code for potential stylistic or formatting issues.
* runs ChkTeX version 1.7.9 on .tex files in your repository.
* .chktexrc configuration file
* If used with pull-request, files changed will be annotated with the error and warning messages from ChkTeX
* Inconveniences (**REJECTED**):
  * ChkTeX Action Summary: ONLY reports error and warning messages in summary, messages are ignored and not displayed at all
  * Leads to build fail of pipeline if warnings detected
  * BUG: If no warnings are defined but only messages, script fails: index out of bounds - errors[error_index].context.append(line) (e.g. [here](https://github.com/skloibi/sw1-latex-exercise-ci/actions/runs/14601966430/job/40962052139))
### super-linter ([link](https://github.com/super-linter/super-linter?tab=readme-ov-file#summary-outputs))
* Super-linter is a ready-to-run collection of linters and code analyzers, to help validate and fix your source code.
* Multiple linters for different languages.
* Retrieves modified files from PR on its own (in combination with regex .tex)
* Accepts chktex-config
* Inconveniences (**REJECTED**):
  * Pipeline fails as soon as at least one warning/error has been detected.
  * Displays messages in workflow only.


# Comment on PR (Attach report and post PR comment)
# Upload zipped captured console reports
Capture (potentionally color-coded) console output and convert to HTML file. Said files can be zipped and uploaded as an GitHub artifact.
ansi2html ([link](https://github.com/pycontribs/ansi2html))
Convert text with ANSI color codes to HTML or to LaTeX.
Inspired by and developed off of the work of [pixelbeat](https://www.pixelbeat.org/docs/terminal_colours/) and [blackjack](https://web.archive.org/web/20100911103911/http://www.koders.com/python/fid5D57DD37184B558819D0EE22FCFD67F53078B2A3.aspx).

actions/upload-artifact@v4 ([link](https://github.com/actions/upload-artifact))

## Attach report and post PR comment

### Use octokit API
([link](https://github.com/actions/github-script?tab=readme-ov-file))

To create a regular comment to a pull request timeline, see "[Create an issue comment](https://docs.github.com/rest/issues/comments#create-an-issue-comment) requiring a token."
```
curl -L \
 -X POST \
 -H "Accept: application/vnd.github+json" \
 -H "**Authorization: Bearer <YOUR-TOKEN>**" \
 -H "X-GitHub-Api-Version: 2022-11-28" \
https://api.github.com/repos/OWNER/REPO/issues/ISSUE_NUMBER/comments \
 -d '{"body":"Me too"}'
```
(https://docs.github.com/en/rest/issues/comments?apiVersion=2022-11-28#create-an-issue-comment)

**TOKEN required:** Fine-grained personal access tokens (PAT), GitHub App user access tokens, GitHub App installation access tokens. This can be solved by giving the respective job of the workflow the necessary permissions, as every workflow creates its own PAT according to the given permissions (e.g. contents: write/read/none, pull-requests: write/read/none, issue: write/read/none, etc.).

**Pre-made marketplace Github actions:**

### actions/github-script@v7
```
uses: actions/github-script@v7
script: |
await github.rest.issues.createComment({
        owner: context.repo.owner,
        repo: context.repo.repo,
        issue_number: ${{ github.event.pull_request.number }},
        body: commentBody,
});
```
For future development, this action has been **chosen** in the tex-validation-action, as it provides the full fuctionality of the octokit API.
(https://octokit.github.io/rest.js/v21/#issues-create-comment)

### gavv/pull-request-artifacts@v2
It is necessary to give the PAT (secret) as parameter. However this action was ultimately **rejected**, this repo is archived due to lack of development and maintenance.
(https://github.com/gavv/pull-request-artifacts)

### thollander/actions-comment-pull-request@v3
Commenting a message or a file's content (.txt, .md) is possible. Other features are updating, deleting comments and assigning reactions. In the end, this action was **rejected**, as actions/github-script@v7 provides higher functionality.
(https://github.com/thollander/actions-comment-pull-request)

## Comment on a line in file

### 1. Retrieve modified lines of Pull Request
Extraction of changed lines in files is obtained by using outputs of action GrantBirki/git-diff-action@v2.8.0 (https://github.com/GrantBirki/git-diff-action). It provides the git-diff-output of a pull request in a machine readable JSON format.

Example the following change:
![image](https://github.com/user-attachments/assets/b706e32c-d46a-47d5-9860-f436ada2f9c5)

Output of action is:
```
{"type":"ChangedFile","chunks":[{"type":"Chunk","toFileRange":{"start":7,"lines":7},"fromFileRange":{"start":7,"lines":7},"changes":[
{"type":"UnchangedLine","lineBefore":7,"lineAfter":7,"content":""},
{"type":"UnchangedLine","lineBefore":8,"lineAfter":8,"content":"\\begin{document}"},
{"type":"UnchangedLine","lineBefore":9,"lineAfter":9,"content":""},
{"type":"DeletedLine","lineBefore":10,"content":"This is a text."},
{"type":**"AddedLine"**,"lineAfter":**10**,"content":"This is a test."},
{"type":"UnchangedLine","lineBefore":11,"lineAfter":11,"content":"\\part*{JDK, Ein-/Ausgabe, Berechnungen}"},
{"type":"UnchangedLine","lineBefore":12,"lineAfter":12,"content":"Die folgenden Aufgaben werden Sie mit dem Java Development Kit (JDK), der Ein- und Ausgabe auf der Konsole, sowie einfachen Berechnungen vertraut machen."},
{"type":"UnchangedLine","lineBefore":13,"lineAfter":13,"content":""}]}
]}],"path":"24SS/UE02/Aufgabe/main.tex"}
```

### 2. Use PyGithub to comment on file line (chosen option)
```
token = os.getenv('GITHUB_TOKEN')
g = Github(token)

# Retrieve the repository and pull request
repo = g.get_repo(os.getenv('GITHUB_REPOSITORY'))
pr_number = os.getenv('GITHUB_REF').split('/')
pr = repo.get_pull(int(pr_number[-2]))

pr.create_review_comment(
    body="This is a review comment on line 10.",
    commit=commit,
    path='24SS/UE02/Aufgabe/main.tex',
    line=10
)
g.close()
```

### Use octokit API
```
curl -L \ -X POST \
 -H "Accept: application/vnd.github+json" \
 -H "Authorization: Bearer <GITHUB-TOKEN>" \
 -H "X-GitHub-Api-Version: 2022-11-28" \
 https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/comments \
 -d '{"body":"Great stuff!",
      "commit_id":"6dcb09b5b57875f334f61aebed695e2e4193db5e",
      "path":"file1.txt",
      "start_line":1,
      "start_side":"RIGHT",
      "line":2,
       "side":"RIGHT"}'
```
(https://docs.github.com/en/rest/pulls/comments?apiVersion=2022-11-28#create-a-review-comment-for-a-pull-request)

### Pre-made marketplace Github actions: actions/github-script@v7
```
script: |
github.rest.pulls.createReviewComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              pull_number: ${{ github.event.pull_request.number }},
              body: commentBody,
              commit_id: ${{ github.sha }},
              path: 'your_file_path',
              position: 1 # Optional
});
```
(https://octokit.github.io/rest.js/v21/#pulls-create-review-comment)
BUT only files and lines that exist in diff (outside throws errors)!


### Short-commings:
* Only lines that are present in the GitHub diff can be commented, otherwise an exception is thrown! The remaining warnings need to be summarized in a separate Markdown file.
* Failed to update review-comments using API due to inability of identifying line number in original file of an existing review-comment (only diff-line is given).<br>
Workaround: delete all comments of file to be spell-checked before hand.

## GITHUB_STEP_SUMMARY
Some custom Markdown for each job may be set so that it will be displayed on the summary page of a workflow run. You can use job summaries to display and group unique content, such as test result summaries, so that someone viewing the result of a workflow run doesn't need to go into the logs to see important information related to the run, such as failures.
Job summaries support [GitHub flavored Markdown](https://github.github.com/gfm/), and you can add your Markdown content for a step to the GITHUB_STEP_SUMMARY environment file. To some extent also simple html-tags are accepted, such as 
```
# TITEL 1
<details>
    <summary>Please click here to unfold full report</summary>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
    ## Sed do eiusmod tempor incididunt
    Ut labore et dolore magna aliqua. Ut enim ad minim...
</details>
```
