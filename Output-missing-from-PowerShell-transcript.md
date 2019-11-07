Mixing and matching objects, strings, and write-host with transcription is really tricky.
 
I'm not sure this is bug, per se, but a subtle interaction between the script and how transcription works with our pipelines. I will agree that it is in no way intuitive.
 
One of the things that happens when you emit objects, is that the formatting of those objects gets handled by `Out-Default`, but after the script has completed and since transcription has stopped, that output doesn’t get transcribed. Strings are handled differently, they’re sometimes short-circuited through formatting (but sometimes not). The combination of write-host (which makes an immediate write), write-object <string> (which may get short-circuited through formatting), and output of a `<complexObject>` makes this pretty hard to reason about what’s going to happen. However, there may be a way that you may want to try. See [A POSSIBLE WAY](#a-possible-way).
 
## Variation 1 – your scenario, with the output of a structured object at the end of all of the other operations.

```powershell
PS> cat s2.ps1
remove-item s2 -ea ignore
start-transcript s2 -usemin
write-host "1"
write-output "2"
get-location
write-host "4"
write-output "5"
stop-transcript
 
PS> ./s2.ps1
Transcript started, output file is s2
1
2
 
4
Path
----
/Users/jimtru/src/projects/transcript
5
Transcript stopped, output file is /Users/jimtru/src/projects/transcript/s2
```
 
This one is really confusing, but explainable (but perhaps not satisfying). `Write-Host 4` is visible before `get-location` because Write-Host is hot-rodded directly into the host and emitted (there’s code in transcription which essentially tees the output to the transcript file and the console). Then we have the regular output of `get-location` and `write-output 5` sent as output of the script. Since transcription is turned off before the script exits, it’s not rendered in the transcript, because the objects were sent to the next consumer in the pipeline (in this case, it’s out-default which is what the engine does automatically). The tricky bit is that strings are also somewhat hot-rodded in our formatting, so the first `write-output 2` gets emitted and captured by the transcript, but the insertion of the `get-location` object causes it to be pushed into the stack of things that need actual formatting, which sets a bit of state for any remaining objects which may need formatting (which is why the second `write-output 5` doesn’t get transcripted.
 
```
**********************
PowerShell transcript start
Start time: 20191106114858
**********************
Transcript started, output file is s2
1
2
 
4
**********************
PowerShell transcript end
End time: 20191106114858
**********************
```

## Variation 2 – move the object emission to the beginning

```powershell
start-transcript s3 -usemin
get-location
write-host "1"
write-output "2"
write-host "4"
write-output "5"
stop-transcript
```

We can see that the `write-host` happen before anything, and then the objects start to come out. The string output essentially forces the object to be rendered to the screen, but you'll notice that the transcript contains only the output of `Write-Host`. That’s because those were piped to the formatting after the script turned off transcription.
 
```powershell 
PS> ./s3.ps1
Transcript started, output file is s3
 
1
4
Path
----
/Users/jimtru/src/projects/transcript
2
5
Transcript stopped, output file is /Users/jimtru/src/projects/transcript/s3

PS> cat s3
 
**********************
PowerShell transcript start
Start time: 20191106115142
**********************
Transcript started, output file is s3
 
1
4
**********************
PowerShell transcript end
End time: 20191106115142
**********************
```
 
## Variation 3 – object emission at the end:

We can see that everything but the object is now in the transcript
 
```powershell
PS> cat s4.ps1
start-transcript s4 -usemin
write-host "1"
write-output "2"
write-host "4"
write-output "5"
get-location
stop-transcript
```
 
Here’s the execution flow
 
```powershell
PS> ./s4.ps1
Transcript started, output file is s4
1
2
4
5
 
Path
----
/Users/jimtru/src/projects/transcript
Transcript stopped, output file is /Users/jimtru/src/projects/transcript/s4
``` 
 
And the content of the transcript
 
```
**********************
PowerShell transcript start
Start time: 20191106115255
**********************
Transcript started, output file is s4
1
2
4
5
 
**********************
PowerShell transcript end
End time: 20191106115255
**********************
```

## A Possible Way

Lastly, here’s a slight variation on the original, but now everything will be in the transcript. I’ve taken the code of interest and am calling the formatter forcefully via `out-default`. You’ll notice that the last `Write-Host` call is still out of order, that’s because of the short-circuiting of `write-host` which is a direct call into the host and does not go into the output stream.
 
```powershell
start-transcript s5 -usemin
.{
    write-host "1"
    write-output "2"
    get-location
    write-host "4"
    write-output "5"
} | out-default
stop-transcript
``` 
 
Here’s the execution, followed by the transcript

```powershell
PS> ./s5.ps1
Transcript started, output file is s5
1
2
 
4
Path
----
/Users/jimtru/src/projects/transcript
5
 
Transcript stopped, output file is /Users/jimtru/src/projects/transcript/ 
 
PS> cat s5
**********************
PowerShell transcript start
Start time: 20191106115701
**********************
Transcript started, output file is s5
1
2
 
4
Path
----
/Users/jimtru/src/projects/transcript
5
 
**********************
PowerShell transcript end
End time: 20191106115701
**********************
```