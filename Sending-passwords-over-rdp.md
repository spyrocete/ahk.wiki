The {Shift} is to correct an issue with rdp and shift getting stuck when sending keys that use shift as modifier.  

```
^+!y::
	sleep 3000
	send user@domain{Tab}
	send, N{Shift}wwwww{Raw}^
	send {Enter}
return
```