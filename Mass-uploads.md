If you already have data stored in some way (i.e. a csv file or other database) it is possible to mass upload this to Murmurations.

1. First you would need to decide which schema/s you wanted to create profiles against
1. Next you would need to create uniquely named .json profile files from the data you have using a custom script 
1. Next you would need to check that these files validate against your selected schema/s (see https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Testing-your-schema---example )
1. When you’re sure your profiles validate correctly you would need to upload all the profile.json files to a web server somewhere, so they each have a unique URL
1. Finally you would need to submit the list of unique URLs to the Murmurations Index, which you can do using cURL (see https://github.com/MurmurationsNetwork/MurmurationsProtocol/wiki/Index-cURL-commands) or in other ways via the API (see https://app.swaggerhub.com/apis-docs/MurmurationsNetwork/IndexAPI/1.0 )

Clearly this is a little bit technical - and you will probably need a developer to help you with some / all of these steps.

Whether it is worth the effort largely depends on how much data you already have.

Ultimately we need an 'upload CSV' option ...  which carefully creates profiles according to the data in the CSV file, and makes sure these validate against the slected schema/s, hosts these (probably via MPG) and then submits all the node profile URLs to the Index. But we don’t have that yet…

If we can get a small amount of funding to build a tool like that we will!