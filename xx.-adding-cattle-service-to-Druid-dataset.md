It is possible to use CoW through the cattle service in Druid. It depends on the size of the data, if it takes more than 120 seconds to convert your data it will not yet be possible to use the cattle/druid integration, but if the data is not to big it should be possible.
I'm not sure about the location of the tutorial, but this is a copy of it:
1. Create a new organization
2. Add a new member to the organization (the orange “+” sign)
   - select the user “Cattle”
   - add “Cattle” as an owner to the organization
3. Create a dataset (set it to public)
4. Visit this site: http:// cattle.datalegend.net/webhook_shooter
5. Upload files to the dataset through the assets page of the dataset
6. When a csv file is uploaded (with or without a json) the web hook will automatically convert it into a graph.
(You’ll receive a mail when this step is completed.)