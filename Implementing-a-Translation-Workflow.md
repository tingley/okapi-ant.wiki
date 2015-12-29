_This section refers to an unreleased feature._

`okapi:ant` implements a basic TMX-driven translation workflow that includes:
* Leveraging source assets against existing TMX per-target locale
* Generating pre-translated target assets based on TMX leverage
* Generating OmegaT translation kits for any untranslated source strings
* Updating TMX files based on the completed translation kits.

This process is implemented with the `okapi:translate` task, which is typically run in twice over the course of the workflow:
* `okapi:translate` is run to leverage source assets against existing TMX.  This will create pre-translated target assets and, if necessary, generate OmegaT translation kits for translation.
* The kits are translated in OmegaT.
* `okapi:translate` is run a second time to regenerate the target assets and update the TMX to include the completed translations.

## Using `<okapi:translate>`

### Usage

#### The `<okapi:translate>` element

| Attribute | Definition | Required? |
| --------- | ----- | ------- |
| `srcLang` | Source language/locale | Required |
| `tmDir` | Directory containing TMX files. **This directory must exist.** | Optional; defaults to `l10n` |
| `workDir` | Directory where translation kits are created and stored | Optional; defaults to `work` |
| `targetDir` | Directory where target files are generated. **This directory must exist.** | Optional; if unset, target files are generated with sources |
| `filterConfigDir` | Directory to search for custom filter configurations | Optional; defaults to `l10n` |
| `inEnc` | Input encoding | Optional; defaults to platform default |
| `outEnc` | Output encoding | Optional; defaults to platform default |
| `matchThreshold` | TM leverage results below this threshold (0-100) will not be applied | Optional; defaults to 95 |
| `srx` | Path to SRX file to use for (optional) segmentation step | Optional |

#### Specifying source files

Source files for translation are specified by using nested `<fileset>` elements within `<okapi:translate>`.

#### Specifying filter configurations

Non-default filter configuration mappings can be specified by using nested `<filterMapping>` elements.

| Attribute | Definition | Required? |
| --------- | ----- | ------- |
| `extension` | File extension to map, including `.` | Required |
| `filterConfig` | Filter configuration to use | Required |

A `filterMapping` element might look like this:

    <filterMapping extension=".xml" filterConfig="okf_xmlstream@custom_xml" />

In this case, a custom filter configuration is used.  The directory specified by the `filterConfigDir` attribute on the `<okapi:translate>` element will be searched for this configuration.

#### Specifying target file locations

Target files are generated within the directory specified by the `workDir` attribute on the `<okapi:translate>` element.  By default, a locale-specific subdirectory will be created, within which the source file path will be recreated.  For example, the French version of a source file `foo/bar/test.html` will be written to `work/fr-fr/foo/bar/test.html`.

This location is mapped using an internal template pattern, which can be optionally overridden using the the nested `<target>` element.

| Attribute | Definition | Required? |
| --------- | ----- | ------- |
| `pattern` | Template pattern; see below for syntax | Required; see default below |

The value of the `pattern` attribute is a String that may mix regular characters with these template variables:

| Variable | Value |
| -------- | ----- |
| `@{targetBase}` | The `targetDir` directory |
| `@{dir}` | Directory path within source hierarchy |
| `@{file}` | File name |
| `@{locale}` | The locale code |
| `@{extension}` | The file extension, including `.` |

The default behavior is produced with a default pattern of

    @{targetBase}@{locale}/@{dir}@{file}@{extension}

However, other values are possible.  For example, you could embed the locale code within the target filename itself using

    <target pattern="@{targetBase}@{dir}@{file}_@{locale}@{extension}" />

Using the example above, this would produce a French target file of `work/foo/bar/test_fr-fr.html`.

#### Example
An example of using the `okapi:translate` task can be found in the `examples/translate` directory.

### Putting it all together

*This section needs updating*

Usage:
- Place TMX files (one for each target language) in a top-level directory such as `l10n` (configurable via the `tmdir` parameter).
- Specify all files to be translated via `<fileset>`s. The translated files will be output to `source/file/path/${basename}_${targetLocale}.${ext}`.
- Specify `<filterMapping>`s if using custom filters or if Okapi cannot auto-detect an appropriate filter.
- OmegaT translation kits will be automatically generated in `${tmdir}/work` for any languages that are detected to be incomplete. Suppress this by setting
  e.g. `-Dokapi.generate=false`.
- OmegaT translation kits that have been modified will automatically be post-processed to generate a new TMX for the kit's language in `${tmdir}`.

Additional supported parameters (specified as attributes on `<okapi:translate>`):
- `tmdir`: The location of the TMX files and tkit `work` directory. `l10n` by default.
- `inEnc`: The encoding of the input files. The default value depends on your system. This is only used if the filter cannot detect the proper encoding.
- `outEnc`: The encoding of the output files. The default value depends on your system.
- `matchThreshold`: The minimum required matching percentage for leveraging
- `filterConfigDir`: The location of any custom filter configurations. `tmdir` is used
  by default.
- `srx`: The path of an SRX file to be used for segmenting. Specify this relative
  to the repository root.

Notes:
- You will likely want to add `/${tmdir}/work` to your `.gitignore` file.
- You may also want to ignore translated versions of your files. Ex:
  If your source is `Strings.properties` then ignore `Strings_*.properties`.
- You can also explicitly invoke the translation post-processing with
  `<okapi:post-translate srcLang="en-us" />`.
- If your source strings contain leading or trailing whitespace, you may have to
  adjust OmegaT's handling of whitespace in order to get perfect matches.
- Correct handling of inline codes requires OmegaT 3.1.0 or later, with
  Options > External TMXs > Use XML for standalone tags turned ON.