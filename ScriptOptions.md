## Options of the `font-patcher` script

![](https://github.com/ryanoasis/nerd-fonts/raw/master/images/nerd-fonts-patcher-logo.png)

This explains the `font-patcher` command line options for version `v3.0.2-79 (4.6.0)`.

```
Nerd Fonts Patcher v3.0.2-79 (4.6.0) (ff 20230101)
usage: font-patcher [-h] [-v] [-s] [--variable-width-glyphs] [--debug [{0,1,2,3}]] [-q] [--careful]
                    [-ext EXTENSION] [-out OUTPUTDIR] [--makegroups [{-1,0,1,2,3,4,5,6}]] [-c] [--codicons]
                    [--fontawesome] [--fontawesomeext] [--fontlogos] [--material] [--octicons] [--powersymbols]
                    [--pomicons] [--powerline] [--powerlineextra] [--weather] [--boxdrawing]
                    [--configfile CONFIGFILE] [--custom CUSTOM] [--dry] [--glyphdir GLYPHDIR] [--has-no-italic]
                    [-l] [--metrics {HHEA,TYPO,WIN}] [--name FORCE_NAME] [--postprocess POSTPROCESS]
                    [--removeligs] [--xavgcharwidth [XAVGWIDTH]] [--progressbars | --no-progressbars]
                    font
```
#### positional arguments

<details><summary>
<code>  font                  </code>The path to the font to patch (e.g., Inconsolata.otf)
</summary>text</details>

#### options

<details><summary>
<code>  -h, --help            </code>show this help message and exit
</summary>text</details>

<details><summary>
<code>  -v, --version         </code>show program's version number and exit
</summary>text</details>

<details><summary>
<code>  -s, --mono, --use-single-width-glyphs</code>Whether to generate the glyphs as single-width not double-width (default is double-width) (Nerd Font Mono)
</summary>text</details>

<details><summary>
<code>  --variable-width-glyphs</code>Do not adjust advance width (no "overhang") (Nerd Font Propo)
</summary>text</details>

<details><summary>
<code>  --debug [{0,1,2,3}]   </code>Verbose mode (optional: 1=just to file; 2*=just to terminal; 3=display and file)
</summary>text</details>

<details><summary>
<code>  -q, --quiet           </code>Do not generate verbose output
</summary>text</details>

<details><summary>
<code>  --careful             </code>Do not overwrite existing glyphs if detected
</summary>text</details>

<details><summary>
<code>  -ext EXTENSION, --extension EXTENSION</code>Change font file type to create (e.g., ttf, otf)
</summary>text</details>

<details><summary>
<code>  -out OUTPUTDIR, --outputdir OUTPUTDIR</code>The directory to output the patched font file to
</summary>text</details>

<details><summary>
<code>  --makegroups [{-1,0,1,2,3,4,5,6}]</code>Use alternative method to name patched fonts (default=1)
</summary>text</details>

#### Symbol Fonts

<details><summary>
<code>  -c, --complete        </code>Add all available Glyphs
</summary>text</details>

<details><summary>
<code>  --codicons            </code>Add Codicons Glyphs (https://github.com/microsoft/vscode-codicons)
</summary>text</details>

<details><summary>
<code>  --fontawesome         </code>Add Font Awesome Glyphs (http://fontawesome.io/)
</summary>text</details>

<details><summary>
<code>  --fontawesomeext      </code>Add Font Awesome Extension Glyphs (https://andrelzgava.github.io/font-awesome-extension/)
</summary>text</details>

<details><summary>
<code>  --fontlogos           </code>Add Font Logos Glyphs (https://github.com/Lukas-W/font-logos)
</summary>text</details>

<details><summary>
<code>  --material, --mdi     </code>Add Material Design Icons (https://github.com/templarian/MaterialDesign)
</summary>text</details>

<details><summary>
<code>  --octicons            </code>Add Octicons Glyphs (https://octicons.github.com)
</summary>text</details>

<details><summary>
<code>  --powersymbols        </code>Add IEC Power Symbols (https://unicodepowersymbol.com/)
</summary>text</details>

<details><summary>
<code>  --pomicons            </code>Add Pomicon Glyphs (https://github.com/gabrielelana/pomicons)
</summary>text</details>

<details><summary>
<code>  --powerline           </code>Add Powerline Glyphs
</summary>text</details>

<details><summary>
<code>  --powerlineextra      </code>Add Powerline Extra Glyphs (https://github.com/ryanoasis/powerline-extra-symbols)
</summary>text</details>

<details><summary>
<code>  --weather             </code>Add Weather Icons (https://github.com/erikflowers/weather-icons)
</summary>text</details>

#### Expert Options:

<details><summary>
<code>  --boxdrawing          </code>Force patching in (over existing) box drawing glyphs
</summary>text</details>

<details><summary>
<code>  --configfile CONFIGFILE</code>Specify a file path for JSON configuration file (see sample: src/config.sample.json)
</summary>text</details>

<details><summary>
<code>  --custom CUSTOM       </code>Specify a custom symbol font, all glyphs will be copied; absolute path suggested
</summary>text</details>

<details><summary>
<code>  --dry                 </code>Do neither patch nor store the font, to check naming
</summary>text</details>

<details><summary>
<code>  --glyphdir GLYPHDIR   </code>Path to glyphs to be used for patching
</summary>text</details>

<details><summary>
<code>  --has-no-italic       </code>Font family does not have Italic (but Oblique), to help create correct RIBBI set
</summary>text</details>

<details><summary>
<code>  -l, --adjust-line-height</code>Whether to adjust line heights (attempt to center powerline separators more evenly)
</summary>text</details>

<details><summary>
<code>  --metrics {HHEA,TYPO,WIN}</code>Select vertical metrics source (for problematic cases)
</summary>text</details>

<details><summary>
<code>  --name FORCE_NAME     </code>Specify naming source ('full', 'postscript', or concrete free name-string)
</summary>text</details>

<details><summary>
<code>  --postprocess POSTPROCESS</code>Specify a Script for Post Processing
</summary>text</details>

<details><summary>
<code>  --removeligs, --removeligatures</code>Removes ligatures specificed in JSON configuration file (needs --configfile)
</summary>text</details>

<details><summary>
<code>  --xavgcharwidth [XAVGWIDTH]</code>Adjust xAvgCharWidth (optional: concrete value)
</summary>text</details>

<details><summary>
<code>  --progressbars        </code>Show percentage completion progress bars per Glyph Set (default)
</summary>text</details>

<details><summary>
<code>  --no-progressbars     </code>Don't show percentage completion progress bars per Glyph Set
</summary>text</details>
