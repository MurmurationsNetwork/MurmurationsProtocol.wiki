This doc assumes a basic understanding of the [common terms](https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Common-terms) we use when working with Murmurations.

**1. Create your schema**
* Decide what data you want to collect - i.e. which fields you require
* Follow the steps outlined in the [Murmurations Library readme](https://github.com/MurmurationsNetwork/MurmurationsLibrary) to:
* [Create your schema](https://github.com/MurmurationsNetwork/MurmurationsLibrary#creating-a-schema)
  * See also [details on how to write the metadata section](https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Adding-metadata-to-your-schema)
* [Test your schema](https://github.com/MurmurationsNetwork/MurmurationsLibrary#testing-your-schema)
* [Upload your schema to the library](https://github.com/MurmurationsNetwork/MurmurationsLibrary#adding-your-schema-to-the-library) 

**2. Create a test profile using your new Schema**

When you create a pull request for a new schema we will merge it into the staging branch first for testing. Once your pull request is merged into the staging branch and is listed in the [staging branch of the Schema Library](https://github.com/MurmurationsNetwork/MurmurationsLibrary/tree/staging/schemas) you will be able to create a test profile, via the [staging URLs](https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Development-URLs):
* Visit the [staging Murmurations Profile generator](https://test-mpg.murmurations.network)
* Click Create Profile
* Select your schema in the list, click next
* Fill in the required fields, click next
* Post your Profile to the staging Index (by either hosting it yourself and entering its URL, or hosting it on the staging MPG) 
* Visit the https://test-aggregator.murmurations.network and select your schema to see your test profile on the map / in the directory.
* If it all looks good let us know and we will merge your schema into the master branch of the Library.

**3. Query the Index for your test profile and plot it on your map**

You can collect a list of profile URLs which validate against your schema by [querying the Index ](https://app.swaggerhub.com/apis-docs/MurmurationsNetwork/IndexAPI/1.0). For example, https://index.murmurations.network/v1/nodes?schema=murmurations_map-v1 returns a list of 
`"geolocation"`,`"last_validated"`, and `"profile_url"`s for the profiles which validate against the `"murmurations_map-v1"` schema.

Once you have the list of profile URLs which validate against your schema you can visit these to access the latest version/s of the profile data, and store this in your local database to provide the data to your map, directory or aggregator. If you don't have a map, or other aggregator, setup you could copy the code for our demo.

**4. Tell your sector or network Members how and where to make profiles, or upload a batch**

Your network members can now start adding themselves to your map by:
* Selecting your schema in the MPG - and hosting these themselves, or with Murmurations
* Filling in your own form, designed according to your schema, and then [submitting their profile URLs to the Index](https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Index-cURL-commands)

If you have lots of profile data already you can upload a batch:

* Create individual JSON profile files and save these to unique URLs
* Tell the index about them via cURL

**5. Sit back and relax in the knowledge that your map / directory will be updated automatically**
