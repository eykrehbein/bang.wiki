# Contribute your own !bangs

It seriously takes just a minute.

1. Fork this repository
2. Open [commands/commands.json](commands/commands.json)
3. Add an entry to the `cmds` array
4. Check that the entry doesn't collide with any of our [Guidelines](#Guidelines-for-!bangs)
5. Commit the change with the following name `[Add Shortcut] SHORTCUT_NAME` (replace `SHORTCUT_NAME` with the actual name of the page etc.)
6. Create a pull-request and fill out the PR template

When the PR got merged, reload your browser in order to use your new extension

### Format of a command

```js
{
  "cmd": "!YOUR_COMMAND", // The command with an exclamation mark in front of it. e.g. "!a" (required)
  "name": "MyWebsite Name", // The Name of the Website. e.g. "Amazon". Do not enter .com or any other TLD (required)
  "target": "https://mywebsite.com", // The Default URL to redirect to if no search term is provided (required)
  "target_s": "https://mywebsite.com/search?q={{q}}" // The Search URL string (optional)
}

```

Variables/Placeholders:

1. **`{{tld}}`**

   > - If your URL contains a TLD (top-level-domain) that differs by location e.g. `amazon.com` and `amazon.co.uk`, make sure you replace the TLD string with this placeholder. For instance, `https://amazon.com` becomes `https://amazon.{{tld}}`.

2. **`{{lang}}`**
   > - The same procedures as with `{{tld}}`. For instance, Wikipedia has a static TLD (`.org`) but differs in it's subdomain. They use language tags like `en` or `fr` in there. That's what will be inserted by `{{lang}}`. Example: `https://en.wikipedia.org` becomes `https://{{lang}}.wikipedia.org`.

Care! Just use {{tld}} **OR** {{lang}} in one string.

3. **`{{q}}`**
   > The search query placeholder. Place it at the position where the search goes. Example: `https://google.com/search?q={{q}}`, because if you search for e.g. `shoes`, the search term looks like `https://google.com/search?q=shoes`

# Guidelines for !bangs

Please:

- Don't create a command that already exists
- Don't create a command that refers to a page that hosts _Illegal_ content
- Don't create a command that refers to a page that hosts _Pornographic, mature in content, or gratuitously or overly sexual_ content
- Don't create a command that refers to a page that hosts _Racist, sexist, or otherwise offensive_ content
- Don't create a command that refers to a page that hosts _Shockingly graphic, grotesque, or obscene_ content
