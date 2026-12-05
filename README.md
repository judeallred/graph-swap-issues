# graph-swap feedback and bug reports

This is the public place to report bugs, ask questions and suggest improvements for **graph-swap**, the Chia swap router that finds the best route for a trade across open offers on Dexie and Splash.

The graph-swap source code lives in a separate repository. This one holds no code: it exists only for issues, so anyone can file one.

## Filing an issue

[Open a new issue](https://github.com/judeallred/graph-swap-issues/issues/new?template=feedback.yml). Search the [existing issues](https://github.com/judeallred/graph-swap-issues/issues) first, and add to one that already describes your problem rather than opening a duplicate.

A good bug report says:

- **What you did**: the steps, in order, that lead to the problem. For a swap, the pair and the amount you entered.
- **What you expected** and **what happened instead**, with the exact text of any error message.
- **Browser and device**: for example Chrome 131 on macOS, or Safari on iPhone.
- **Wallet**: Sage (with its version) or Chia Cloud Wallet, and whether it was connected at the time.
- **The status bar**: the colour of the dot at the bottom left and the `gen` number at the bottom right, if you can see them.
- **Screenshots or a screen recording**, if they help show the problem.

Ideas and feature requests are welcome too. Say what you were trying to do and what would have made it easier.

## Please do not post secrets

Never paste a seed phrase, private key, or anything that would let someone spend your coins. Wallet addresses and offer files are public on chain and fine to share, but share them only if you are comfortable with that.

## What happens next

Issues are read by the maintainer, and there is no guaranteed response time. Security problems that could put funds at risk should not be posted in public: say in a new issue that you have a security report and ask for a private contact, without the details.
