# Release notes

## Version: 0.6.0 build 22
feat: new skill issue-writing (version 1.0): rules and templates for new issues. General rules (written for a reader who was not in the conversation, title = symptom or outcome, one issue per problem, observation apart from explanation with conclusions marked confirmed or assumed, versions of all participating systems, code locations without line numbers, minimal and masked evidence, tasks as a checklist). Bug template: problem with severity (critical, major, minor) and its consequences, steps to reproduce with preconditions and the behaviour of external systems as steps of their own, optional evidence, expected behaviour per step with its source and open decisions, cause with version, task with failing test, acceptance and the integration-test candidate. Feature template: goal, current state, testable requirements with out of scope, optional design notes, acceptance criteria, task in the order of the feature-development workflow. common-development 1.8: §1.4 names the skill for new issues; bug-fixing 1.8: refers to it, its practical hints for creating issues moved there.

## Version: 0.5.1 build 21
doc: bug-fixing 1.7: step 6 also checks whether the fix resolves a known deviation listed by the partner test project; if so, the report names it and the linked issue of the test project gets a comment (its tagged test fails and is updated there).

## Version: 0.5.0 build 20
feat: new skill drawio-diagrams (version 1.0): draw.io diagrams of Markdown documents; preliminaries (the VS Code extension Draw.io Integration hediet.vscode-drawio must be installed, how to check it, the user installs it), the white background rectangle under the whole drawing (first cell after the default layer, default style, margin of 10 px, enlarged with the drawing) so that the exported PNG stays readable in a dark view, export of the PNG next to the source and its embedding in the document. To be extended.

## Version: 0.4.5 build 19
doc: common-development 1.7, feature-development 1.4, bug-fixing 1.6: new §1.4 "Changing issues": the title and the text of an issue stay as written (only the box of a done item is ticked); extensions, decisions and dropped items go into comments; when a sub-task outgrows its issue or its concept changes, a new issue explains the work in detail and carries over every open item, and the old issue is closed with a comment naming its replacement.

## Version: 0.4.4 build 18
doc: post-task 1.6: Rule 4 "Record manual deployment steps" no longer prescribes the entry format (title, precondition, a checkbox per stage); an entry follows the format defined in the header of the group's file, concrete for the deployer (exact command, data files prepared by the agent), and entries of a done deployment stay as history.

## Version: 0.4.3 build 17
doc: bug-fixing 1.5 and feature-development 1.3: an issue with open items is also closed when the user explicitly asks for it or when its open items were moved to other issues; the closing comment names the reason or the issues that continue the work.

## Version: 0.4.2 build 16
doc: post-task 1.5: new Rule 4 "Record manual deployment steps": when a change needs an activity on a stage that the release and deployment scripts do not do (database data, bucket files, secrets or settings of a stage, order of deployments), the agent records it at the time of the change in the group's file of manual deployment steps (in the head project, named by its site map; proposed to the user if missing), with issue, precondition and one checkbox per stage; commit text and commit are now Rules 5 and 6.

## Version: 0.4.1 build 15
feat: uncommitted-projects 1.1: the Markdown report gives per project the open command and the changed files in fenced code blocks, which can be copied with one click; the table keeps branch and counts only.

## Version: 0.4.0 build 14
feat: new skill uncommitted-projects (version 1.0): reports the projects of a group (file <group>-partner-projects.txt in the head project, symlinks in the members) with uncommitted files or unpushed commits, as Markdown or plain text, with the changed files and the code command that opens each project in VS Code; script list-uncommitted-projects.sh in the skill directory.

## Version: 0.3.0 build 13
feat: new skill issue-stack (moved from aia-commons, version 1.0): several GitHub issues processed one after another as a stack of pull requests; README.md in the skill directory for the people who review and merge (repository settings, merge sequence, PRs vs. branches, recovery of a closed PR).

## Version: 0.2.0 build 12
feat: new skills security-audit/web-client and security-audit/node-server with the shared method.md, README.md.

## Version: 0.1.8 build 11
doc: bug-fixing 1.4 and feature-development 1.2: the agent closes an issue itself as soon as it is complete (task list done, all checks pass, work committed) with a comment naming the version, the commit and the checks; issues with open items stay open, a root issue is closed after its sub-issues; a procedure the user asks for in a task wins. Replaces "ask the user once per task how issues are closed".

## Version: 0.1.7 build 10
doc: bug-fixing 1.3: new section "Bugs across several projects": agree with the user how issues are closed, a root issue in the leading project (owner of the rule or interface), dependent issues in the partner projects including the test project, linked in the tracker as sub-issues and "blocked by" dependencies, work in dependency order, keep the issues current (references in release notes and commit texts, ticked task lists, progress comments); step 7 reports the issues as links. Learned from the first cross-project bug tracked with GitHub issues (aia-server, aia-frontend, aia-test).

## Version: 0.1.6 build 9
doc: Skills made generic: bug-fixing step 6 checks partner projects for integration-test candidates; common-development defines the "Partner projects" site-map section (§1.1) and whole-file responsibility (§2.7); post-task semver examples, carrier lookup and commit step corrected; project-specific paths removed from typescript and angular skills; stale rule references fixed. 

## Version: 0.1.5 build 8
doc: Skills updated: angular, common-development, typescript. 

## Version: 0.1.4 build 7
doc: Post-task updated.

## Version: 0.1.3 build 6
doc: Post-task, Angular and TypeScript skills updated.

## Version: 0.1.2 build 5
doc: Post-task and rest.API skills updated.

## Version: 0.1.1 build 4
doc:Added symlink-skills.sh script.

## Version: 0.1.1 build 3
doc:Added Angular and TypeScript skills.

## Version: 0.1.0 build 2
doc: Extracted feature-development, bug-fixing, and testing skills from common-development skill.

## Version: 0.0.1 build 1
Initial commit
