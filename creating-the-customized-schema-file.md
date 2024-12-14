MMM-Config provides 3 (really 4) ways to create the schema for a module

    1. the detection way 

       MMM-Config will read your modules defaults:{} section and build a ***schema** and **form** to match, and use the default values to 
       define how the fields are used AND fill in the **value** section
       this is the easiest way, and may br enough, if your module as good declarations of its configuration fields

       

    2. the assisted way 

       a file in the module folder called MMM-Config.overrides.json, can provide the desired definition for the fields this will create a 
       form with all the fields defined as specified, BUT the usage (list of choices, ...) may not be correct


    3. the custom way 

       MMM-Config provides a command to generate the entire module schema/form/value contents that can be customized. This provides the form 
       developer with the ability to make good use of text descriptions and field usage for a better user experience
```
       create_form_for_module.sh (or .cmd on windows)  modulename
```
       this will generate and create the file MMM-Config.schema.json in the module folder, where MMM-Config would look for it. 
       * (warning it WILL NOT overwrite the same named file, so if you have one and try to generate a new one, oops.. no change, and no warning)

       I built some customizations before, and accidentally ran the command again, and wiped out all the work I did. oops
       you can just rename the existing file and run again..

       the good news, if you created the overrides file in choice 2 above, then it will be used when creating the schema file in step 3
       the result MAY be good enough, but

       having the custom file, and your module README, you could make some simple changes
        
            * if you didn't build an enum list for the overrides, or didn't think it was a choices list, you could do that 

              for example, in MMM-NewsAPI there are four fields that are used as selection lists

              choice, type, sortBy and country,

              and we need to clarify that query is an object the overrides file for MMM-NewsApi would be

              {
                "query":{"type":"object"},
                "choice":{"type":"string","enum":["headlines","everything"]},
                "type":{"type":"string","enum":["horizontal","vertical"]},
                "sortBy":{"type":"string","enum":[" ","relevancy", "popularity", "publishedAt"]},
                "country":{"type":"string","enum":[
			" ","ae","ar","at","au","be","bg","br","ca","ch","cn","co","cu","cz","de","eg","fr","gb",
			"gr","hk","hu","id","ie","ve","za","il","in","it","jp","kr","lt","lv","ma","mx","my","ng",
			"nl","no","nz","ph","pl","pt","ro","rs","ru","sa","se","sg","si","sk","th","tr","tw","ua","us"]}
              }
              all we had to do was copy the text from the MMM-NewsAPI README.md file for the text of the choices. and change the single 
              backtic quote to double quotes require by JSON

              these selection list fields now make the data entry easier for the user, and provide data integrity for the author as the data 
              will be as expected (no typos etc)

     4. there is a partial customized way for the objects, and places where you used null for strings you can edit the 
        module js file and update the defaults with an example js structure, for strings use "" for this exercise,
        and THEN run the generator, it will create the schema and form sections.

        then you can restore your js file using git, you replace ${modulename} with your module name
        git checkout ${modulename}.js

