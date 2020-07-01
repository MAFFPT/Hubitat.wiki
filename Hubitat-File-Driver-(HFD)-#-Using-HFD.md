## Using HFD

Finally, **"The Good"** part!

### Reading from a file

Call the **read** method of the specific VD created for the file
  
>
> *myLogFileDevice*.read ()
>
  
  where:
     
  - ***myLogFileDevice*** is the object that references the VD you have created 
  
Then, read the **fileContents** attribute of the device
  
>
> *myStringVariable* = *myLogFileDevice*.currentValue ("fileContents", true)
>
  
  where:
    
   - ***myStringVariable*** is the String variable to receive the contents of the fil
   - ***myLogFileDevice*** is the object that references the VD you have created
   - **"fileContents"** is the attribute where you will find the file contents (this attribute name is fixed)
   - **true** argument is to force the reading of the attribute skipping the cache, reading the last information from the database
     
**NOTE** 
   
 It has been observed some delay between the execution of the **read** command and the availability of the file contents at the **"fileContents"** attribute.
   
 To avoid data inconsistency, it has been added a delay (pause) at the end of the execution of the **write** and **append** commands to give time to the HE to update the attribute. This delay, expressed in miliseconds is stored, for now, in a internal driver constant:
   
 >
 > @Field static Long _afterCommandDelay = 250
 >
    
 If this value is deemed sufficient, it will stay that way. However, in case if you need to increase this value to fit your particular HE hub enviroment, please report it to me. If necessary, I can create a driver's preference variable to store that value and made easier to change it.

### Writing to a file

Call the **write** method of the specific VD created for the file
  
>
> *myLogFileDevice*.write (*content to be written*)
>
  
  where:
     
  - ***myLogFileDevice*** is the object that references the VD you have created
  - ***content to be written*** is - guess what ... - the string to be written to the file! It can be a literal string, a variable, a string value returned from a function, method, etc.
  
**NOTE**

  When ask for a write operation, two things can happen:
  
  - If the file does not exist yet, it will be created and the ***"content to be written"*** will be stored in it
  - If the file already exists, its contents will be **overwritten**, and the ***"content to be written"*** will be stored in it
  
  So, **be careful** when requesting a **write** operation!

### Appending to a file

Call the **append** method of the specific VD created for the file
  
>
> *myLogFileDevice*.append (*content to be appended*)
>
  
  where:
     
  - ***myLogFileDevice*** is the object that references the VD you have created
  - ***content to be appended*** is the string literal or string variable to be appended to the end of the file

## Final words

I hope that everything works as expected ... 
