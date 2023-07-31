In this exemple, i will create a event which will be called every time a mod is loading. I'm calling it ``LoadedAddonEvent``
# Step 1 - Create the event class
Extend your event class to the class ``Event``
```java
public class LoadedAddonEvent extends Event {

}
```

# Step 2 - Add things to your event for more detail
For my case, i want that the event return the mod which has been loaded, to get informations of it. So i'm gonna to use ``ApareMod``
```java
public class LoadedAddonEvent extends Event {
	private ApareMod mod;
	
	public LoadedAddonEvent(ApareMod mod) {
		this.mod= mod;
	}
	
	public ApareMod getLoadedMod() {
		return mod;
	}
}
```

# Step 3 - Saving the event to the Event Factory of the API
You will need to make a instance of your event class.
```java
LoadedAddonEvent myEventInstance = new LoadedAddonEvent((ApareMod) myModInstance);
```
Then add the listener to the API.
```java
ApareAPI.getEventFactory().addEvent(myEventInstance);
```

# Step 4 - Triggering/Calling the event
Add this line
```java
ApareAPI.getEventFactory().fireEvent(myEventInstance);
```