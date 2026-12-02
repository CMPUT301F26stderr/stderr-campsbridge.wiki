Two screen recordings of the final build ([`final` release](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/tag/final), main at 879f811f), plus the list of user stories it implements.

- [Full walkthrough](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/videos/full-walkthrough.mp4) (3.5 min): every user story, played on four phones side by side. Each scene shows its user stories at the top, and taps and typing are drawn on screen. Recorded on local Firebase emulators.
- [Wow factors](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/videos/wow-walkthrough.mp4) (1.5 min): Alex finds stays on the reservation map and messages Jordan, Jordan replies from the owner Inbox, and Alex reads the reply. Recorded on the live project.

## Wow factors

- WOW 1 Reservation map ([RS6 #162](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/162), [PR #228](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/228)): active and past reservations as pins on a map; a pin lists its stays and each opens the reservation.
- WOW 7 Two-way reservation messaging, our own and approved for Final ([MSG1 #163](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/163), [MSG2 #198](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/198), [PR #225](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/225)): one conversation per reservation, so entrants can reply to owners, with unread counts on both sides.

## Implemented user stories

### Entrant

- US 01.01.01 Search for campsites
- US 01.01.02 Filter by location, date and guests
- US 01.01.03 See filtered campsite list
- US 01.01.04 See campsite summary information
- US 01.01.05 See campsite details
- US 01.01.06 Join lottery from campsite details
- US 01.02.01 Join a lottery waiting list
- US 01.02.02 Leave a lottery waiting list
- US 01.03.01 Notification when winning a lottery
- US 01.03.02 Notification when losing a lottery
- US 01.04.01 See available dates after winning
- US 01.04.02 Choose campsite and dates after multi-campsite win
- US 01.04.03 Decline a winning reservation
- US 01.05.01 Receive reservation confirmation
- US 01.05.02 Receive reservation by notification (Inbox; CSV not offered)
- US 01.06.01 View active reservations
- US 01.06.02 View past reservations
- US 01.07.01 Cancel a reservation
- US 01.07.02 Receive cancellation confirmation by notification (Inbox; CSV not offered)
- US 01.07.03 Update profile information
- US 01.08.01 Delete my profile
- US 01.09.01 Identified by device, no username or password
- US 01.10.01 Opt out of notifications
- US 01.11.01 See app policy and guidelines
- US 01.12.01 Open campsite details from QR code
- US 01.13.01 Rate a campsite
- US 01.08.02 Add, update or remove profile image (archived in course doc)
- US 01.13.02 Post a campsite review (archived in course doc)
- US 01.14.01 Message the owner about my reservation (archived in course doc)

### Campsite Owner

- US 02.01.01 Register a campsite
- US 02.01.02 Provide campsite details
- US 02.01.03 Update campsite details
- US 02.01.04 View my campsite details
- US 02.02.01 Generate a unique campsite QR code
- US 02.03.01 View my campsites
- US 02.04.01 List a campsite in a lottery
- US 02.04.02 List multiple campsites in one lottery
- US 02.04.03 Set a registration period
- US 02.04.04 Set a booking period
- US 02.04.05 Set the number of winners
- US 02.04.06 Update a lottery listing
- US 02.04.07 Set an optional waitlist capacity
- US 02.05.01 Automatic draw after registration closes
- US 02.06.01 View booked dates for my campsite
- US 02.07.01 View active reservations
- US 02.07.02 View past reservations
- US 02.07.03 View cancelled reservations
- US 02.08.01 Reject a reservation
- US 02.09.01 View lottery waitlist entrants
- US 02.10.01 Notify waitlist entrants
- US 02.10.02 View sent notifications
- US 02.11.01 Entrants confirm rules before reserving
- US 02.12.01 Message an entrant who is reserving
- US 02.02.02 Share a lottery with other campsite owners (archived in course doc; team backlog numbered it US 02.04.08)

### Administrator

- US 03.01.01 Remove campsites
- US 03.02.01 Remove profiles
- US 03.03.01 Remove images
- US 03.04.01 Browse campsites
- US 03.05.01 Browse profiles
- US 03.06.01 Browse uploaded images
- US 03.07.01 Remove policy-violating campsite owners
- US 03.08.01 Review notification logs
- US 03.11.01 Use admin profile as owner and entrant
- US 03.12.01 Review owner-to-entrant message logs
- US 03.09.01 Remove campsite ratings (archived in course doc)
- US 03.10.01 Remove campsite reviews (archived in course doc)

All 60 current course stories are implemented. Stories marked archived are listed as archived in the course document. The optional CSV download for US 01.05.02 and US 01.07.02 wasn't built; both stories are met by Inbox notifications.
