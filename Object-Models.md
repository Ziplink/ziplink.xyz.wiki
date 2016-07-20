# Object Models


## Ziplink Model v0.1


This model describes the format of Ziplink objects as used at all points outside of the storage module (the storage module may handle Ziplink data in any manner, as long as it returns Ziplinks in the below format).

    {
        ID: String, //The external ID of the Ziplink
        name: String, //The name of the Ziplink
        sublinks[{
            url: String //The URL of the sublink
            protocol: enum: [ 'http:', 'https:', 'ftp:' ]
        }]
    }