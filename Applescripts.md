Just some small applescripts I have been using lately

### Cheat sheet

Get some syntax info.. Go to script editor, File -> Open Directory -> choose application

````applescript
(* Check if item present in list *)
set myList to ["item1", "item2", "item3"]
if "item2" is in myList
  say "Found the item"
end if
````

### Open application

````applescript
tell application "Mail" to activate
````

Open but not activate (open in background)

````applescript
tell application "Mail" to launch
````

## Mail

### Disable/enable account

`Account name` is the name you have given you'r account in Mail

````applescript
tell application "Mail"
  set enabled of account "Account name" to true
  set enabled of account "Account name" to false
end tell
````


### Get sent Mail messages

````applescript
on run
  set window_from to (current date) - (weeks * 2)
  set window_to to current date
	
  tell application "Mail"
    set results to {}
    set msgs to (messages of sent mailbox whose date sent ≥ window_from and date sent ≤ window_to)
    repeat with msg in msgs
      set the end of results to {subject:subject of msg, datetime:date sent of msg, sender:sender of msg as string}
    end repeat
	
    results
  end tell
end run
````

### Get properties

````applescript
tell application "Mail"
  properties of account "Rubynor"
end tell
````

## iTunes

````applescript
if application "iTunes" is running
  tell application "iTunes" to pause
end if
````