This doc assumes a basic understanding of the [common terms](https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki) we use when working with Murmurations.

**1. Create your schema**
* Decide what data you want to collect - i.e. which fields you require
* Copy the format of the [Murmurations Map schema](https://github.com/MurmurationsNetwork/MurmurationsLibrary/blob/master/schemas/murmurations_map-v1.json) and name and save your schema as a .json file
* Add new fields by referencing existing fields in the Library, for example:
```
"name": {
      "$ref": "../fields/name-v1.json"
    }
```
* Or write new fields directly into your schema. You can see the format of other field types in the [field library](https://github.com/MurmurationsNetwork/MurmurationsLibrary/tree/master/fields) and the [Complementary Currency schema](https://github.com/MurmurationsNetwork/MurmurationsLibrary/blob/master/schemas/complementary_currencies-v1.json)
* [Test your schema](https://github.com/MurmurationsNetwork/MurmurationsLibrary#testing-your-schema)
* [Upload it to the schema library](https://github.com/MurmurationsNetwork/MurmurationsLibrary#adding-your-schema-to-the-library) 

**2. Create a test profile using your new Schema**
> 1. Visit the [Mururations Profile generator](https://mpg.murmurations.tech)
> 1. Click Create Profile
> 1. Select your schema in the list, click next
> 1. Fill in the required fields, click next
> 1. Save your test Profile - you have 2 options:
> > 1. **Host your own profile:** Copy the JSON code of your profile, from { to } and paste this into a text file on your computer, call it whatever-you-want.json, and upload it to somewhere publicly accessible on the internet.
> > 1. **Host your profile with Murmurations:** By selecting ‘Host profile for me’ and clicking Next
> 6. Tell the Index where you hosted your test Profile
> > 1. If you got Murmurations to host your test profile for you this has already been done in the background. Visit the [MPG Dashboard](https://mpg.murmurations.tech/dashboard) to see the status of the test profile.
> > 1. If you chose to host the test profile yourself, copy the full URL of the profile and enter it in the box on the MPG, where it says ‘example: https://your.site/subdirectory/profile.json’ and click Next.

**3. Query the Index for your test profile and plot it on your map**
**---NB - We need better instructions here - the WP plugin only works for V0.1 of the Inedx ATM---**
> 1. Download the new WP plugin and set up your map - coming soon
> 1. If you have your own mapping UI and database set up already you can import get a list of nodes which validate against your schema by [querying the Index ](https://app.swaggerhub.com/apis-docs/MurmurationsNetwork/IndexAPI/1.0)

**4. Tell your sector or network Members how and where to make profiles, or upload a batch**
> 1. By selecting your schema in the MPG - and hosting these themselves, or with Murmurations
> 1. Or via a your own form, designed according to your schema, and then [submitting the URL to the Index](https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Index-cURL-commands)
> 1. Or by simply copying an existing JSON profile file and changing the appropriate data (only for geeks!)
> 1. If you have lots of profile data already you can upload a batch
> > 1. Create individual JSON profile files and save these to unique URLs
> > 1. Tell the index about them via cURL

**5. Sit back and relax in the knowledge that your map / directory will be updated automatically**
