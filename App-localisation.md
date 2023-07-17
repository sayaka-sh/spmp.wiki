###### Page under construction

SpMp has two types of localised strings: App strings and external strings

## App strings

Standard Android-style app strings used for UI, stored in XML files contained in [shared/src/commonMain/resources/assets/](https://github.com/toasterofbread/spmp/tree/main/shared/src/commonMain/resources/assets/). Each language has its own 'values' directory under 'assets' containing a 'strings.xml' for the actual string data.

To add a new language, find the tag for the language [here](https://stackoverflow.com/a/7989085), and create a new 'values' directory inside 'assets', appended with the language tag. For example, the Korean values directory would be 'values-ko', or 'values-ko-KR' for South Korea Korean. Then create a 'strings.xml' in that directory and populate it with strings. You may want to copy an [existing strings.xml](https://github.com/toasterofbread/spmp/blob/main/shared/src/commonMain/resources/assets/values/strings.xml) for reference. 

Strings marked as untranslatable should be ignored. If a string's usage is unclear, try searching for its key in the app's source code.

## External strings

When the app retrieves recommendations or song info from YouTube, it can only request a single language for the data to be provided in. This means that because of SpMp's feature of setting separate UI and song metadata languages, data is requested from YouTube in the metadata language rather than the UI language. This data may also come with UI strings, such as for the home recommendations feed, but these strings cannot be used directly because they do not match the app's UI language setting (as they were requested using the metadata language).

To work around this, SpMp
