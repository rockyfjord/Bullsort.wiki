1:<br>
Title: **Initial problem**<br>
Priority: 1<br>
Units (Story Points): 21<br>
As a Fulfillment employee, I want to scan barcodes from my personal device, so that we can complete the sorting process without the use of the physical shipping labels and without having to type the barcodes on the personal device.<br><br>

~~2:<br>
Title: **Multiple captures**<br>
Priority: 1<br>
Units (Story Points): 13<br>
The application should allow as many captures as the user requires. Hitting the finished button will move the application to the screen that displays all barcodes detected by the camera.~~<br>
Dev note: The application no longer requires image capture.<br><br>

3:<br>
Title: **Application keeps captured images**<br>
Priority: 1<br>
Units (Story Points): 5<br>
I noticed the application is keeping all of the pictures that I capture in the application's images folder and it keeps generating barcodes for images I've captured in the past. Can you make the application clear the images folder after the barcodes are displayed and the user hits 'Done' to return to the main screen?<br><br>

4:<br>
Title: **App doesn't work at all stores**<br>
Priority: 1<br>
Units (Story Points): 2<br>
As an employee at another store, I'd like to be able to use this application for container IDs. Could you add a feature that allows the user to enter the 4-digit store ID?<br><br>

5:<br>
Title: **Enumerate the barcodes generated**<br>
Priority: 2<br>
Units (Story Points): 5<br>
The max number of shipping barcodes that an employee can scan at a time is 50. There needs to be an indicator for the number of barcodes or multiple pages if the number of barcodes is greater than 50.<br><br>

~~6:<br>
Title: **Additional Feature**<br>
Priority: 3<br>
Units (Story Points): 2<br>
As a Team Member that uses backroom location barcodes frequently, I'd like the application you are working on to handle the location format as well. This way you can capture either a single/list of 13 digit shipping barcodes or a single/list of location IDs using the camera. They are in the format 01A 000A00 - Backroom, row, section, divider.<br>~~
Dev note: We've added these to the image analysis.<br><br>

~~7:<br>
Title: **Cooler and Freezer Locations not working**<br>
Priority: 3<br>
Units (Story Points): 1<br>
As a Team Member that uses backroom location barcodes frequently, I'd like the application you are working on to handle dairy, meat, produce and frozen coolers as well. I noticed these locations appear like 01C, 01M, 01P, 01F, etc.<br>~~
Dev note: There was a minor issue with the regular expression patters. Let us know of any outlier cases.<br><br>

8:<br>
Title: **Save Store location setting**<br>
Priority: 4<br>
Units (Story Points): 1<br>
As an employee at another store, I don't like entering my store ID when I use the application. Can you have the Bullsort application remember my storeID setting?<br><br>

~~9:<br>
Title: **Delay before displaying the barcodes**<br>
Priority: 4<br>
Units (Story Points): 13<br>
There is a slight delay before displaying the barcodes after capturing multiple images. Can this be smoothed out?<br>~~
Dev note: We are continually working to improve this application.<br><br>

10:<br>
Title: **Camera captures incorrect barcodes**<br>
Priority: 4<br>
Units (Story Points): 5<br>
Can the app check a barcode against the others captured to see how similar the first 7 digits are? This would help to filter out false positives.