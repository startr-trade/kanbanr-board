# Naming: the provr family and the Corpus

The person, 21 Nov 2026: "The family of products that provr provides as a SaaS solution is fine for cross-referencing. I guess the context is important (corpus for a collection of public/private repos used for testing our product)."

## The rule

- **The provr family is named.** provr and the products it offers (kanbanr, katalogr, and the family's other products) may be named wherever one product refers to another as a product: an integration, a dependency, the offer.
- **The Corpus is not.** The **Corpus** is the collection of repositories, public or private, used to test kanbanr: its walkthroughs, migration trials and evidence runs, including open-source projects tried as migrations. When a repository appears as a test subject it is a *Corpus project*, never named, even if it is also a family product. Where one must be told apart, it gets a neutral alias with its shape, such as "Corpus-A, a Rust CLI".
- **Context decides.** The same project is named when it is the product being integrated with, and is "a Corpus project" when it is the thing kanbanr was tried on.
- **Names outside both** (private projects, people, accounts, organisations, servers) never appear; the privacy pass ([MNT-012](/p/kanbanr/feature/MNT-012)) checks for them.
