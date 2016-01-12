I was recently (back in 2012) asked to be a Boy Scout Merit Badge Counselor for the new “Game Design” merit badge. This was very interesting to me because of my background in game design. I developed and sold several computer games back in the 80’s for the Atari ST and the Apple II (Yeah pretty 8-bit retro, for sure!).

Anyways, I found that one of the current game developing platforms is called “Unity 3D”. This is a cross-platform game engine with over one million developers.

Expecting that I would need to teach this to some Boy Scouts, I dove in and created and simple car that I drove around my simulated world. I then ‘re-created’ one of the ‘retro’ games that ran on the Apple II called Flip-Out. It came together pretty quickly, and I was very impressed with the physics engine that allows you create your objects and let them interact with each other just the way they would in the real world.

Unity has an awesome “Asset Store” modeled after the Apple “App Store”. I found a cool “Physics Platform” template – That really got me thinking about immersive environments, and what I would do with it.

“Family History” was whispered in my ear one day (Oct 10 2013), and then light broke through the next day (Oct 11 2013) when I started creating a static demo of a 3D Family Tree world that my avatar could walk and jump through.

Are you still reading? 

January 2015 update: 
I have been working over the holidays getting the Family Search GEDCOMx API connected into my Visual Studio C# development environment. I've started with the initial C# Scripts that I created in Unity3D for the initial demo, and started to merge the two.

I now have made contact with the FamilySearch Sandbox, and am reading in Family Groups into the format I'll use to populate the 3D world.

In order for you to get this to work, you will need a Developer Key and a Sandbox Login to www.FamilySearch.org.  These go into the FamilySearch.Config file.

I feel better after my initial check-in into GitHub. I was starting to be concerned about source code and version control, and just the sanity of having a master copy of this somewhere besides just on my computer.

January 12th update:
I've reworked this to just be a File Utility.  My thought right now is that the 3D Application would not have to deal with connections to Family History Sources and the likes, and just read in an XML file that has the data in the format that matches the objects and structures in the 3D Application.