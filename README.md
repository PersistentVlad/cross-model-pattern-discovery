# Cross-Model Pattern Discovery

This project uses Persistent Reasoning Light (PR Light) to study whether reasoning patterns discovered with a teacher model can help Qwen3-0.6B produce shorter solutions while preserving accuracy. The hypothesis and experimental design are awaiting review.

- [Research plan](RESEARCH_PLAN.md)
- [PR Light architecture](README-PR-Light.md)
- [ThinkingCap-Test rules and setup](thinkingcap/README.md)

PR Light retains its original directory layout. Three sets of instructions for building the original alpha were omitted from this snapshot. The upstream revision below contains those instructions and their history.

The `thinkingcap/` directory contains the full ThinkingCap-Test snapshot. Run the commands in its README from that directory. The upstream licenses are available in [LICENSE](LICENSE) and [thinkingcap/LICENSE](thinkingcap/LICENSE).

## Source revisions

- [Persistent Reasoning Light at d04be3e](https://github.com/PersistentVlad/persistent-reasoning-light/commit/d04be3e99fbe3407bb6b5f2e13aa443a07f54de6)
- [ThinkingCap-Test at 965a54c](https://github.com/BottleCapAI/ThinkingCap-Test/commit/965a54cdc0339c91c93174c5cb8fcddd1725315e)
