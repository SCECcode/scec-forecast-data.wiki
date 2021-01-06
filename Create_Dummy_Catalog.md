Here is how to get to a dummy catalog:

https://forecast.derivacloud.org/chaise/recordset/#2/Core:Instance@sort(RCT::desc::,RID)

This URL says use the chaise/recordset application on catalog #1 on schema Core and table Instance.  Sort based on creation time and record ID.

I would suggest that to move forward we 1) create a GitHub repo for us to interact through. 2) Create a simple ER diagram that captures some of the data that we are interested in.  Doesn’t have to be complete, we will change it for sure… evolution is part of the process.  If you can agree on what might be an interesting start, we can go from there.  What we want is boxes, arrows and attributes.  A big part of what we capture is relationships, so think a little bit about carnality, as that is usually pretty useful thing to include.

The other aspect of the ER diagram to think about is define term sets.  They don’t have to be from a controlled vocabulary (they can if you have it), but we really don’t like using free text for anything other then text fields or descriptions.  So when you think about the value of associated with an attribute, it can be a primitive type, or a term set… it should not be text unless its really descriptive text.
