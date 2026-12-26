# Roadmap

Work not yet done in this module.

- **Why the 404 page needs a workaround.** The base layout replaces the page
  Hugo gives it for a 404 with the one `GetPage "404"` finds. Find out
  exactly why that is needed, and say so there or take it out.
- **A simpler way to underline.** The `u` shortcode guesses from its position
  and a comma at the end whether it is a paragraph. An underlined paragraph
  could carry `{.underlined}` instead, which leaves the shortcode for text
  within one.
