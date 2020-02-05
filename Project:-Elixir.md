* Website: https://elixir-lang.org
* Source code: https://github.com/elixir-lang/elixir

Ideas are listed in no particular order.

### Idea #1: Two-Factor Authentication for Hex

Implement Two-Factor Authentication for package publishing in Hex.pm.

**Expected results:** 2FA implementation for Hex.pm (server), Hex (client), possibly rebar3 (via hex_core)

**Knowledge prerequisites:** Elixir, Erlang (hex_core)

**Possible Mentors:** Eric Meadows-Jönsson, Wojtek Mach

### Idea #2: Package vulnerability disclosure for Hex

Add the ability to report vulnerabilities in Hex packages via a form on the https://hex.pm/ website. A group of trusted moderators will be notified that will either accept or reject the report, if accepted the package owners will be notified. After the fix is released, or after a deadline passes, a security advisory will be posted for the package. A good proposal would describe what other features could be part of the project.

**Expected results:** A website form to report vulnerabilities and an interface for the moderators to triage reports and post security advisories.

**Knowledge prerequisites:** Elixir

**Possible Mentors:** Eric Meadows-Jönsson

### Idea #3: Extend Makeup (the syntax highlighter used by ExDoc) with support for new languages

ExDoc supports syntax highlighting thanks to the Makeup package. The way to add support for new language is to write new lexers (one lexer per language). Currently the only supported language is Elixir.

The goal of this idea is to implement lexers with support for new languages. The suggested languages are:

  * HTML
  * Javascript
  * CSS

Other languages may be added. Implementing lexers is relatively time-intensive, and someone working full time for one or two months can probably make impressive progress.

**Expected results:**

  * Be able to use ExDoc to document projects written in other BEAM languages. This is now possible as the BEAM provides a standard documentation chunk where language compilers can dump documentation information
  * Make it easy to document projects that deal with the web, by supporting syntax highlighting of the following languages: HTML, Javascript, CSS, HTML+EEx

**Knowledge prerequisites:** Elixir

Mentors: Tiago Barroso, José Valim