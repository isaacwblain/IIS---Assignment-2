# IIS---Assignment-2
README, project report and story board

Project status
- Developed: A walkthrough simulating how my cars interfaces interact with the driver to keep their attention on the road. The powerpoint slideshow displays 3 scenarios which all manage a different manifestation of distraction in drivers through various interfaces.
    
- Simulated: As the drivers behaviours are tracked, the system changes how it measures and responds to the drivers eyes. It details what the driver should be paying attention to and warnings are given in progressively more insistent mannerisms if the driver persists to not focus on the road. It does this through simulated verbal, audible and visible interfaces which a driver should respond to. 
    
- Planned: The project is limited to behaviours displayed in the early weeks of driving with level 2 capable cars and therefore behaviours after that aren't accounted for. Therefore, it would be a planned move to research how driver behaviour changes as months pass. Furthermore, the fatigue monitor will measure all drivers the same however not all drivers are the same and some will display fatigue in different ways. for example mouth movements rather than eye closure. Finally, tactile sensitivity has been proven to provoke faster responses by humans; developing a vibration based warning system would be beneficial in situations the car needs to alert the driver quickly.

Project technology

Across the project I have used
- Claude: Feedback and research collection
- ChatGPT: Image generation
- Microsoft PowerPoint: Project report and storyboard walkthrough
- driagrams.net: System diagram

- PERCLOS/eye trcking camera: to feedback to the car where the drivers attention is
- HUD projector: create the AR image overlay on the windscreen
- Cabin speakers: projects the warning chimes and verbal warnings

I have not come to a final conclusion on whether a camera is the best instrument to measure the fatigue and attention direction of a person but as it would be the most convenient by far it is the solution I ended up  using. Futhermore, the threshold values for the glance time and fatigue markers are yet to be found. 

How to run
- Open the PowerPoint file, A2_storyboard.pptx, or find the slides at the bottom of the project report.
- Click through the slides which will go through 3 scenarios with the drivers actions and system responses detailed in the report.

Development record
- Changed the reset method from a simple eye-direction test to a cumulative timer so glances ahead wouldn't immediately reset the alarm procedure
- Instead of placing hazardous areas on a dashboard screen I simulated a HUD so the drivers eyes can remain on the road while also paying closer attention to areas the car can't reliably sens
- Designed the interface which would be used to test drivers awareness which was measured and summarised in assignment 1.
- Designed a system that suggests a driver finds a rest on long journeys utilising the cabin camera and measuring PERCLOS whereas previously there had been no consideration for the length of time people are driving for.
- Restructured my report and kept citations accurate from the feedback I received from assignment 1

AI assistance

Over the course of this project I have used Claude AI to help with gathering research materials for both assignments and interpreting the some parts of the assignment brief. I then went and confirmed that the papers and sources that Claude had suggested matched with what it had summarised. All concepts and design choices are my own and feedback was given by CLaude.

The main contribution was made by ChatGPT, which created the walkthrough images that are in the storyboard section of my Github. I went over them and asked it to remake some images which didn't fit with what I had imagined the system to display.


