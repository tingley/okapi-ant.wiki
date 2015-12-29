_This section refers to an unreleased feature._
_This feature is experimental._

okapi-ant allows you to execute an arbitrary Okapi pipeline on a set of source files to produce target files or other execution artifacts.  This is done using the `okapi:exec-pipeline` task.

## Using `<okapi:exec-pipeline>`

`<okapi:exec-pipeline>` supports these attributes:

| Attribute | Definition | Required? |
| --------- | ----- | ------- |
| `srcLang` | Source language/locale | Required |
| `tgtLang` | Target language/locale | Required |
| `srcEncoding` | Source encoding | Optional; defaults to platform default |
| `tgtEncoding` | Target encoding | Optional; defaults to platform default |
| `plnPath` | Path to pipeline (`.pln`) file to execute | Required |
| `filterConfigDir` | Directory to search for custom filter configurations | Optional; defaults to `l10n` |
| `outputDir` | Directory for output files | Optional; defaults to project base directory |

### Specifying source files

Source files for translation are specified by using nested `<fileset>` elements within `<okapi:exec-pipeline>`.

### Target files and execution artifacts

Target files will be generated in the `outputDir`, following the same file hierarchy as the corresponding source file.

Pipeline artifacts (such as translation kits or reports) may be generated in the project base directory.  This is a limitation of Okapi; we're looking for a workaround.

### Specifying filter configurations

Non-default filter configuration mappings can be specified by using nested `<filterMapping>` elements.

| Attribute | Definition | Required? |
| --------- | ----- | ------- |
| `extension` | File extension to map, including `.` | Required |
| `filterConfig` | Filter configuration to use | Required |

A `filterMapping` element might look like this:

    <filterMapping extension=".xml" filterConfig="okf_xmlstream@custom_xml" />

In this case, a custom filter configuration is used.  The directory specified by the `filterConfigDir` attribute on the `<okapi:exec-pipeline>` element will be searched for this configuration.

### Example

A runnable example can be found in the `examples/exec-pipeline` directory.  This pipeline will execute a simple text transformation on the source files to replace all translatable text with the letter `x`.