# Profile README decisions

The personal site ([stvnbvsts.github.io](https://stvnbvsts.github.io/)) is the live CV. This profile README is a short workbench page. It answers who I am, what I'm building now, and where to find the rest.

## Kept

- **Terminal block.** A `whoami` / `cat now.txt` code block at the top. It matches the dotfiles and Zsh theme, is plain text, and can't break. Update the `now.txt` line when focus changes. The prompt string `stvnbvsts@stvnbvsts ~ $` matches the personal site.
- **Catppuccin Frappé badges.** The CV, YouTube and Instagram links are static shields.io badges in the same palette as the personal site. They are static, so they don't depend on stats services.
- **Personal info lives here.** Interests and hobbies moved from the personal site to this README, so the site can stay a professional CV.

## Dropped

- **Banner image.** The gig poster took the whole first screen and said nothing about the work. It was removed and won't come back.

## Left out

- **Light/dark screenshot** of the Zsh prompt or the Gigtape CLI using `<picture>`. Real work to show, but another image to keep current.
- **Auto-updating feed.** A scheduled GitHub Action that writes the latest YouTube videos or Gigtape releases into the README. It stays fresh by itself but adds a workflow to maintain.
- **Stats cards or the contribution snake.** Generic, and hosted card services are often down.
