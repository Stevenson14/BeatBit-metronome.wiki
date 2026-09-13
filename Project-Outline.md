Project Description
	BeatBit is a cross-platform mobile metronome application designed for musicians, educators, and anyone who wants to learn or practice music. The application aims to bridge this gap by addressing high audio latency, unintuitive user interfaces, and a lack of visual feedback, especially for live musical performances. BeatBit will provide extreme accuracy for rhythmic tracking, customizable tempo dynamics for the user, setlist management, and visual/haptic tempo feedback, similar to digital pulse apps such as Soundbrenner. The target audience would include professional and student musicians, music educators and ensemble conductors, and live music performers requiring synced setlists. 

Problem Addressing
The problem I want to address is ultimately simplifying and modernizing a metronome to fully assist and guide musicians and others into success. Standard OS-level audio APIs typically can cause jitter, or micro-delays, which in turn can cause inconsistent timing, which is not to the musicians' benefit. The most bare-bones metronome applications can rely on vibration or screen flashes to indicate the BPM. However, if you are playing a loud instrument, you may ignore those signals. Traditional metronome hardware and mobile applications can lack support for complex time signatures, accent patterns, and even dynamic tempo changes for the musician. Especially for higher-level players, implementing accelerandos/ritardandos is most likely in practice. In a live environment, likely either a concert or a recital, musicians lack any type of cloud synchronization for setlists, custom song tempos, and even synchronization across band members. 
Platform
The target operating systems would consist of Android 10.0+ (API Level 29+). The development framework is built upon React Native/Expo in order to allow cross-platform code reusability, while at the same time leveraging modules for efficient audio execution.  Hardware integration would use built-in device haptic engines (Android Vibrator API) and Bluetooth Low Energy (BLE) for future integration with any wearable devices; however, this is not a feature that will be on full display on release. 
Front/Back end Support
Front-End Architecture
	1. User Interface Layer:
•	React Native components, styled with atomic design principles
•	Responsive and smooth 60 FPS wheel/dial interface for dynamic BPM changes
2. Audio & Timing Engine:
•	Android AAudio / OpenSL ES via NDK (Native Development Kit) integrated with Java Native Interface: Eliminates Android system audio jitter
•	High-Precision Scheduler: Java combined with System.nanoTime() ensures accurate timing, even if the screen is idle, locked, or the app is running in the background. This implements sub-millisecond thread scheduling
•	Background Services: A Java-based Android Foreground Service is implemented to prevent the OS Memory Killer from interrupting the metronome thread altogether
3. Haptic & Visual Drivers:
•	Android Vibrator API: Java implementation to incorporate pulse feedback for the user
•	Screen-Edge Flash: Dynamic accelerated animations that are executed on the UI thread, using ValueAnimator, which is synced together with audio callbacks
Back-End Architecture Architecture
	1. Application Backend:
•	Core Stack: Java with Spring Boot Framework hosted on either GCP or AWS Elastic Beanstalk
•	API Design: RESTful APIs built in Java for user profiles, metadata for specific songs, and setlist synchronization for the user
2. Database Architecture:
•	Local Store (Mobile Device): Room Persistence Library (Java) layer over SQLite to implement zero-latency offline access to the songs, setlists, and custom tempo presets inside BeatBit
•	Cloud Database: PostgreSQL or Firebase Firestore, for backup within the cloud, cross-device syncing, and community setlist sharing altogether
3. Authentication & Security:
•	OAuth 2.0 and JWT (JSON Web Tokens) will be handled via Spring Security, which supports Google Sign-in and Email credentials
4.  Real-Time Synchronization Layer:
•	Java WebSocket Server (Spring WebSockets / Netty): Enables 10 ms real-time tempo and state broadcasting from a master device to multiple band member devices at once, creating efficient synchronization. 
Functionality
	Core Metronome Engine:
	1. Tempo Range: 20 BPM to 400 BPM with millisecond accuracy
	2. Time Signature & Subdivision Customization: Support for simple, compound, and complex time signatures, including 3/4, 4/4, 6/8, 7/8, 11/16
3. Subdivision Options: Quarter notes, eights, sixteenths, triplets, quintuplets, and custom accented beats are all included
	4. Sound Library: Sounds include woodblock, digitized beep, acoustic rimshot, cowbell, and any custom sample can be uploaded
Advanced Practice Tools:
	1. Incremental Tempo Trainer: Auto-increases the BPM based on the number of every bar to build up speed 
	2. Mute/Section Trainer: Randomly mutes bars to test the internal time-keeping function
	3. Polyrhythm Engine: You can play two independent rhythm tracks at the same time
Live Performance & Organization:
	1. Setlist Builder: Create, save, and order song presets, which include BPM, time signature, beat accents, and duration)
	2. Band Sync Mode: Host/Client WebSocket enabling a single master device to control tempos on all other connected devices simultaneously
	3. Stage Mode: Full-screen visual display with BPM readouts
Design (Wireframes)
Screen Hierarchy: 
	1. Main Metronome Dashboard:
•	Central rotary wheel dial for changing BPM
•	Tap Tempo button, calculates intervals over 4 taps
•	Accent matrix, can toggle mute, sub-beat, main beat, or high accent per beat
2. Setlist Manager: Drag-and-drop list view of songs with tempo triggering
3. Practice Trainer Screen: Parameter setup for incremental speed testing and muting drills
4. Settings & Hardware Config: Audio latency tool, haptic intensity slider, and dark mode/high-contrast stage mode
Design Principles:
•	Dark Mode Native: Decreases battery consumption during lengthy practice sessions, and in turn also prevents glare
•	Large Touch Targets: Ergonomically designed for quick and efficient adjustments while playing a musical instrument

