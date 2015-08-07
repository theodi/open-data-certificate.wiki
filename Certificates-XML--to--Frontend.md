**1: there are XML files in prototype/jurisdictions**

Q: these XML files contain artefacts of earlier version of certificates, when the XML was parsed by javascript for the front end

A: No, the questionnaire is divided into two sections. The general questionnaire (stored in `prototype/translations/certificate.en.xml`) containing the questions for General, Techincal and Social sections and the legal portion (stored in `prototype/jurisdictions/certificate.GB.xml`) for questions relating to copyright and IP ownership that differ by country or legal jurisdiction.

**2: there is a surveyor.xsl in prototype/ : this is an XSL transform that translates these XML files into `/surveys/odc_questionairre.$COUNTRY_CODE.rb` and `/surveys/translations/odc.$COUNTRY_CODE.en.yml`**

the steps involved in this translation are detailed in `prototype/HOWTO.md`  
it does this by running a rake task employing example-translation.xlsx? The prototype/HOWTO.md makes reference to the following  
`bundle exec rake translations:update TRANSLATIONS=translations.xlsx COUNTRY={country code eg. CZ} LANG={lang code eg. cz}`  

Q: there is no translations.xlsx file in that directory, is this correct

A: the translations.xlsx is saved from google docs when a translation has been made. It's 3 columns
the first is an xpath to the node in the file that needs translating, the second column is the English text and the third column is the translation text.

The rake tasks to update translations in the newer version will be
`bundle exec rake translations:pull[$COUNTRY_CODE]` to update translations for a country.
`bundle exec rake surveys/odc_questionnaire.$COUNTRY_CODE.rb` to create the the survey files so the `odc.$COUNTRY_CODE.en.xml` can be created and uploaded to Transifex

**3: the `surveyor` gem parses the `odc_questionairre.$COUNTRY_CODE.rb file`, and loads the survey into the models**
`Survey`, `SurveySection`, `Question`, `QuestionGroup`,`Answer`, `Dependency`, `DependencyCondition`.  
which are stored in `app/models`

> Q: the `....$COUNTRY_CODE.rb` files are therefore static or likely to be amended if changes are made to any file in the prototype directory  
> Q:these files are then controlled by which controllers?  
> Q: these models are tested by which tests?  

Q: **DRY query** - Within the surveys directory there is a transform subdirectory containing another surveyor.xsl file, which is 10 lines longer than prototype/surveyor.xsl

A: **This is half way through a refactor for translations.**
The `surveyor.xsl` that is in `/prototype` is the original which processes `prototype/translations/certificate.$language_code.xml` and `prototype/jurisdictions/certificate.$COUNTRY_CODE.xml` into the surveyor description file (`surveys/odc_questionnaire.$COUNTRY_CODE.xml`)

The `surveyor.xsl` that is in surveys is my new version that has a few changes and uses the questionnaire xml files in `surveys/definition/questionnaire.general.xml` and `surveys/definition/questionnaire.jurisdiction.$COUNTRY_CODE.xml`.

The reason it's different is the versions in `prototype/` expect the language in the xml to be translated. For example for the Mexican questionnaire `prototype/translations/certificate.es.xml` and `prototype/jurisdictions/certificate.MX.xml` will be in Spanish but should otherwise be identical to `certificate.en.xml`, so when the survey is loaded it stores the text that is in Spanish in the database. This only gives one language option for filling in the questionnaire for Mexico.

In the new version that I'm working on `surveys/definition/questionnaire.general.xml` and `surveys/definition/questionnaire.jurisdiction.MX.xml` would both still be in English and when the xml files are translated to `surveys/odc_questionnaire.MX.xml` it also writes out `surveys/translations/odc.MX.en.xml`, we can then load that into Transifex (the translation tool we are using) so we can get someone to translate it to Spanish. We can then download and get a `surveys/translations/odc.MX.es.xml` and the Mexican questionnaire can be displayed in English and Spanish. Enabling us to understand/debug for example the legal section for Mexico without having to understand Spanish.

The reason it's only partly there is it's being done one country at a time, and it's quite a bit of work to go through the history and get to the point where the translations and xml definition is separated out.

> Q: Within the surveys directory there is development subdirectory, @pezholio has indicated these are used for testing - **should a refactor rename this folder to make this more apparent**  
> Q: Within the surveys directory there is  translations directory populated with yml, does this take precedence over prototype/translations  

> Q: the main readme, underneath Surveyor Extensions lists all the models as extensions, with the exception of QuestionGroup, should this be updated?  

> Q: is the entire process detailed above in steps 1,2,3 run as a background task?
