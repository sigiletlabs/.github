# Sigilet Labs

Tools built and released by [Jeremy Levartovsky](https://github.com/JayOfTheKeyboard). Mostly Go, Rust and Python, kept small and fast.

- [soc-thief](https://github.com/sigiletlabs/soc-thief): sleep through the night while it reads your Wazuh alerts. You get one Discord message in the morning, and a page only when something looks like a breach. An AI model gives advice but can't hide an alert. It runs on your own host, reads Wazuh with a read-only account, and sends nothing to a hosted model unless you opt in.

- [ai-quota-meter](https://github.com/sigiletlabs/ai-quota-meter): shows your remaining Claude Code quota on the status line, using Anthropic's own numbers, and switches on Codex's built-in quota display. A single static binary with no network access.

- [axi-rs](https://github.com/sigiletlabs/axi-rs): a small Rust library for command-line tools that AI agents run. Output is compact, a mistyped flag stops the tool with an error the agent can act on, and long lists say how much was cut. On [crates.io](https://crates.io/crates/axi-rs).

Issues and pull requests are welcome on each repo.
