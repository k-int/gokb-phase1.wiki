A number of functions in gokb now require a tipp to be described using external references. These tipp DTO objects can compose the inbound or outbound components of a package. Most importantly, they can be "Marked Up" with problems and error reports. it is critical that we validate tipp level data before processing it. This page sets out the canonical tipp record, and indicates where and how it can be marked up in the event of validation errors

    {
      title_reference:{
        internalId:Long,        /* Optional - if used, don't supply the following */
        title:'String title',   /* Mandatory if not using internalId */
        first_author:'FA',      /* Optional, used in Mongraph Processing for title lookup */
        identifiers:[
          { type:'ns', value:'value' },
          { type:'ns', value:'value' }
        ]
      },
      platform_reference:{
        internalId:Long,        /* Optional - if used don't supply the following */
        name:'String Name'      /* Mandatory if ID not specified */
        identifiers:[
          { type:'ns', value:'value' },
          { type:'ns', value:'value' }
        ]
      },
      package_reference:{
        internalId:Long,        /* Optional - if used don't supply the following */
        name:'String Name'      /* Mandatory if ID not specified */
        identifiers:[
          { type:'ns', value:'value' },
          { type:'ns', value:'value' }
        ]
      },
      coverage_data:[
        { 
          startDate:'',
          startVolume:'',
          startIssue:'',
          endDate:'',
          endVolume:'',
          endIssue:'',
          coverageDepth:'',
          coverageNote:'',
          embargo:''
        },
        {Repeat above for each coverage block}
      ]
    }