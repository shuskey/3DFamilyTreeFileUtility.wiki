Changes Explained - This may also ready like a Journal - Sorry.

**January 2015 update:**

I have been working over the holidays getting the Family Search GEDCOMx API connected into my Visual Studio C# development environment. I've started with the initial C# Scripts that I created in Unity3D for the initial demo, and started to merge the two.

I now have made contact with the FamilySearch Sandbox, and am reading in Family Groups into the format I'll use to populate the 3D world.

In order for you to get this to work, you will need a Developer Key and a Sandbox Login to www.FamilySearch.org.  These go into the FamilySearch.Config file.

I feel better after my initial check-in into GitHub. I was starting to be concerned about source code and version control, and just the sanity of having a master copy of this somewhere besides just on my computer.

**January 12th update:**

I've reworked this to just be a File Utility.  My thought right now is that the 3D Application would not have to deal with connections to Family History Sources and the likes, and just read in an XML file that has the data in the format that matches the objects and structures in the 3D Application.