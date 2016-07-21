**This version has been finalised, no further changes to be made**


### Static: createZiplink(ziplinkData, callback)

Creates and saves a new ziplink, and passes the created ziplink back in a callback if required

ziplinkData


    ziplinkData{
      ziplinkName: String,
      sublinks: [{
        url: String //full url as a string
      }]
    }


callback(err, ziplink)

* err - undefined if ziplink was created successfully

* ziplink - a ziplink object with the properties defined by the [Ziplink Object Model v0.1](https://github.com/Ziplink/ziplink.xyz/wiki/Ziplink-Object-Model-v0.1)



### findByID(ID) //returns the ziplink with the ID provided

ID: String //the external ID of the ziplink (the part that appears in the URL)