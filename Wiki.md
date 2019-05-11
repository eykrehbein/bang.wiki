# What are Bangs?

Bangs are simply shortcuts that you can type and use inside your URL Bar by installing this extension. By doing so, you are able to be significanly more productive. You can expect 3 major advantages:

- Easy accessibility of long Domains: _e.g._ Visit `https://stackoverflow.com` by typing `!so`
- Simply search anything on the page directly from the URL bar: _e.g_ Searching an interesting book of Elon Musk on Amazon becomes easy by typing `!a Elon Musk book`
- Customizability and Internationalization: You can set your default language and TLD on the options page of the extension. On websites, where different languages or TLDs really matter (e.g. `LANGUAGE.wikipedia.org` or `amazon.TLD`), your settings will be automatically inserted like you want them to. Moreover, if you'd like to use a non-default language or domain on a specific website, you can easily accomplish that by adding a hyphen followed by the wanted abbreviation to the command. Example, for Amazon Germany: `!a-de Elon Musk Buch`.

# Installation

This extension is available for Chromium based browsers and Mozilla Firefox.

For both platforms, you can either install the extension [from source](#Installation-from-Source) or download it from the [platform's extension store](#Installation-from-Webstores) for free.

### Installation from Source

1. Download (and unzip) or clone the repository of this project
2. Open your Browser

#### Firefox

3. In Firefox, go to `about:addons`
4. Click on the cog in the upper right-hand corner and select 'Install Add-on from file'
5. Select the `firefox-signed-LATEST_VERSION.xpi` file in the [extension/builds/_LATEST_VERSION_](#) directory
6. Accept the pop-up and your done!

#### Chrome

3. In Chrome, go to `chrome://extensions`
4. Enable the _Developer Mode_
5. Click _Load unpacked Extension_
6. Select the `extension/chrome` directory, and you're ready to go

### Installation from Webstores

[Chrome Store Addon page](https://chrome.google.com/webstore/detail/bang/bndfgjabddmooomlkgjihefcjlcmplop)

[Firefox Store Addon page](https://addons.mozilla.org/en-US/firefox/addon/bang-open-source)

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
