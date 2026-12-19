<p align="center">
  <img src="docs/logo-header.svg" alt="nomos header logo">
  <strong>Bring harmony to your pull requests.</strong>
</p>

<p align="center">
  <a href="https://rubygems.org/gems/nomos"><img src="https://img.shields.io/gem/v/nomos?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/nomos"><img src="https://img.shields.io/gem/dt/nomos?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="nomos.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2.0"></a>
  <a href="https://github.com/ydah/nomos/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/nomos/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/nomos/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/nomos/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://ydah.github.io/nomos/"><img src="https://img.shields.io/badge/website-project-317a66?style=flat-square" alt="Website"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/nomos/issues"><img src="https://img.shields.io/github/issues/ydah/nomos?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#rules">Rules</a> ·
  <a href="#reporters">Reporters</a> ·
  <a href="#how-it-works">How It Works</a>
</p>

---

Nomos evaluates PR metadata and diffs, then reports findings as `message`, `warn`, or `fail`.
It is designed for fast startup, minimal API calls, and clear configuration.

## Features

<a name="features"></a>

- Diff-driven by default with optional lazy diff fetching
- Built-in cache to avoid redundant GitHub API calls
- Parallel rule execution
- Built-in rules plus Ruby DSL for custom checks
- Multiple reporters: GitHub comment, console, JSON
- Strict mode for CI gating

## Installation

<a name="installation"></a>

Add to your Gemfile:

```ruby
gem "nomos"
```

Then install:

```bash
bundle install
```

## Quick Start

<a name="quick-start"></a>

Run in CI or locally:

```bash
nomos run
```

### Required ENV

- `GITHUB_TOKEN` (GitHub API token)
- `GITHUB_REPOSITORY` (e.g. `owner/repo`)
- `GITHUB_EVENT_PATH` (path to GitHub event JSON)

Local override:

- `NOMOS_REPOSITORY` and `NOMOS_PR_NUMBER` if `GITHUB_EVENT_PATH` is not available

### GitHub Actions

```yaml
- name: Nomos
  run: nomos run
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Configuration

<a name="configuration"></a>

Create `nomos.yml`:

```yml
version: 1

reporter:
  github: true
  console: true

performance:
  concurrency: 4
  cache: true
  lazy_diff: true
  timing: false

rules:
  - name: no_large_pr
    type: builtin.no_large_pr
    params:
      max_changed_lines: 800

  - name: require_changelog
    type: builtin.require_file_change
    params:
      patterns:
        - CHANGELOG.md

  - name: custom_rules
    type: ruby.file
    params:
      path: .nomos/rules.rb
```

Performance notes:

- Cache file defaults to `.nomos/cache.json` (override with `performance.cache_path`)
- Use `--no-cache` to disable cache and lazy diff for a single run

### CLI

```
nomos run [--config PATH] [--strict] [--debug] [--no-cache] [--reporter github,console,json]
nomos init
nomos doctor
```

## Rules

<a name="rules"></a>

### Built-in rules

- `builtin.no_large_pr`
- `builtin.require_file_change`
- `builtin.forbid_paths`
- `builtin.require_labels`
- `builtin.todo_guard`

### Ruby DSL (`.nomos/rules.rb`)

```rb
rule "no_debugger" do
  changed_files.grep(/\.rb$/).each do |file|
    if diff(file).include?("binding.pry")
      fail "binding.pry detected", file: file
    end
  end
end
```

Available DSL API:

#### changed_files

Array of changed file paths.

```rb
rule "example_changed_files" do
  changed_files.grep(/\.md$/).each do |file|
    message "Docs updated", file: file
  end
end
```

#### diff(file)

Unified diff for a file (string; empty if unavailable).

```rb
rule "example_diff" do
  if diff("lib/app.rb").include?("binding.pry")
    fail "Debug hook found", file: "lib/app.rb"
  end
end
```

#### pr_title

PR title string.

```rb
rule "example_pr_title" do
  warn "Title should start with [chore]", file: "PR" unless pr_title.start_with?("[chore]")
end
```

#### pr_body

PR body string.

```rb
rule "example_pr_body" do
  fail "PR body must include a checklist", file: "PR" unless pr_body.to_s.include?("- [ ]")
end
```

#### pr_number

PR number.

```rb
rule "example_pr_number" do
  message "Reviewing PR ##{pr_number}"
end
```

#### pr_author

PR author login.

```rb
rule "example_pr_author" do
  warn "First-time contributor", file: "PR" if pr_author == "new-contributor"
end
```

#### pr_labels

Array of label names.

```rb
rule "example_pr_labels" do
  fail "Missing security label", file: "PR" unless pr_labels.include?("security")
end
```

#### repo

Repository identifier (`owner/repo`).

```rb
rule "example_repo" do
  message "Running in #{repo}"
end
```

#### base_branch

Base branch name.

```rb
rule "example_base_branch" do
  warn "Target branch should be main", file: "PR" unless base_branch == "main"
end
```

#### ci

CI context hash.

```rb
rule "example_ci" do
  fail "Missing CI provider info", file: "CI" unless ci["provider"]
end
```

#### message(text, **opts)

Add informational finding.

```rb
rule "example_message" do
  message "Heads up", file: "README.md", line: 1, code: "docs"
end
```

#### warn(text, **opts)

Add warning finding.

```rb
rule "example_warn" do
  warn "Large change set", file: "PR", code: "size"
end
```

#### fail(text, **opts)

Add failure finding.

```rb
rule "example_fail" do
  fail "Missing CHANGELOG entry", file: "CHANGELOG.md", code: "changelog"
end
```

### Adding custom rules

1. Create `.nomos/rules.rb` and define one or more `rule "name"` blocks.
2. Register the file in `nomos.yml` under `rules` with `type: ruby.file` and `params.path: .nomos/rules.rb`.
3. Run `nomos run` (or your CI job) to verify the rule executes.

Example:

```rb
# .nomos/rules.rb
rule "require_docs_change" do
  unless changed_files.any? { |file| file.start_with?("docs/") }
    fail "Docs must be updated for this change", file: "docs/"
  end
end
```

```yml
# nomos.yml
rules:
  - name: require_docs_change
    type: ruby.file
    params:
      path: .nomos/rules.rb
```

## Reporters

<a name="reporters"></a>

- GitHub comment reporter
- Console reporter
- JSON reporter (for post-processing)

## How It Works

<a name="how-it-works"></a>

1. Load PR context from GitHub API or event payload
2. Fetch changed files and patches (lazy diff optional)
3. Run rules in parallel where safe
4. Report findings to configured outputs
5. Exit with CI-friendly status

## Development

```bash
bundle exec rspec
```

## License

MIT License. See `LICENSE` file for details.
