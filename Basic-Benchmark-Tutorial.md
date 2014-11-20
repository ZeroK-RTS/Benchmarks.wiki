The aim of this page is to execute a particular benchmark run. You must use ZKL to use this tool. This benchmark will take 40 to 90 minutes to complete during which you should not use your computer for other things as that would cause uneven load.

Download this repository https://github.com/ZeroK-RTS/Benchmarks to ..\Documents\My Games\Spring\Benchmarks. To do this:
 * Click "Download ZIP" (near the bottom right of the page).
 * Unzip the downloaded file to ..\Documents\My Games\Spring.
 * Rename the folder in "Benchmarks-master" to "Benchmarks" (found in ..\Documents\My Games\Spring).

Your folder tree should now contain the path ..\Documents\My Games\Spring\Benchmarks\Configs. If you have Git you are advanced enough to figure out how to checkout the repository correctly instead.

Open ZKL, click the Settings tab and then click the Benchmarker button. This window allows you to run the benchmarks. If the "Tests (mutators) to use" box is empty you've messed up.

Now we will setup the benchmarks to run. Here is what to do:
 * In the "Tests (mutators) to use" box tick "caiFight.sdd".
 * Select "12cai_no_plop" from the "Start script" dropdown list.
 * Select "ZKL_default" from the "Config" dropdown list.
 * Enter "98.0.1-165-g2523f62" into the "Engine" text box.
 * Click "Add test case" 4 times.
 * Enter "91.0" into the "Engine" text box.
 * Click "Add test case" 4 times.
 * Enter "98.0.1-165-g2523f62" into the "Engine" text box.
 * Click "Add test case" 4 times.
 * Enter "91.0" into the "Engine" text box.
 * Click "Add test case" 4 times.

There should now be 16 lines in the "Test cases to compare" box. Click "Start" to begin the benchmarks.

After an hour or so the benchmarks should be complete. When they are complete click "Open datasheet" to view the results. Copy your results to the central benchmarking spreadsheet found here:

https://docs.google.com/spreadsheets/d/11ocRyWsP_w1_FTrfIzKhQYtzUBzfd5nX0rANDh1yfn4/edit?pli=1#gid=624811569

To do so make a new page and copy your results in. Below your results write some comments on your computer hardware and leave your player name.