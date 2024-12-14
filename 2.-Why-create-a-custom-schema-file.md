There are no specific programmming guidelines or standards for how to write a MagicMirror module. Just Javascript and a little on module layout.

to support configuration overrides, each module needs to create a [defaults:{}](https://docs.magicmirror.builders/development/core-module-file.html#available-module-instance-properties) list of the variables to be used as overridable parameters (from config.js)

MMM-Config uses that defaults:{} object list to construct the form for editing.

however some defintions are ambiguous
in the default calendar the

		titleReplace: {
			"De verjaardag van ": "",
			"'s birthday": ""
		},
titleReplace object is a list of words in the event Title to replace with a different string. (a key/value pair)

this list can be customized by the user in config.js by adding or removing specific strings

so its treated as an array (the form library supports adding/removing things from an array)

the MMM-NewsAPI module uses the similar query structure

		 query: {
					country: "us",
					category: "",
					q: "",
					qInTitle: "",
					sources: "",
					domains: "",
					excludeDomains: "",
					language: "en"
			}
to document chracteristics of a search process over news articles.

BUT the structure is a fixed size. the user cannot ADD a new field to this structuture

another example is in the default calendar, Using a list (array)

		customEvents: []
this an array of objects of a particular format.

     {keyword: "", symbol: "", color: "", eventClass: ""}
but not listed in the defaults section (because Javascript doesn't provide a template/model type syntax)

another is

		excludedEvents: [] 
this is also array of objects of a particular format.

a list of words in event titles AND/OR
a list of OBJECTS {}
  which describe a filter 
		
		from the doc 
			['Birthday', 
			 	'Hide This Event', 
			  {filterBy: 'Payment', until: '6 days', caseSensitive: true}, 
			  {filterBy: '^[0-9]{1,}.*', regex: true}
			]
in each of these cases , and more across many modules, MMM-Config cannot construct a proper form for creating the definitions for those fields, it will try its best, but most times it will get something wrong

but.. the form library DOES provide support for those types of entries, if the definition is created correctly.
