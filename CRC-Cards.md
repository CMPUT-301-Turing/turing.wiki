
## US 01
<table>
    <tr>
        <th colspan="2">User</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain device-based identity (UUID)<br>
            - Maintain shared personal profile information and avatar reference<br>
            - Maintain global notification preferences
        </td>
        <td>
            - DeviceAuthManager (to authenticate without passwords)<br>
            - ImageService (to handle profile avatar)<br>
            - DatabaseManager (to persist user data)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Entrant</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain entrant-specific participation information<br>
            - Maintain relationships to lottery registrations and withdrawals<br>
            - Maintain associations with the entrant's reservations<br>
            - Maintain associations with submitted campsite reviews
        </td>
        <td>
            - WaitingList (to join/leave lotteries)<br>
            - Reservation (to manage bookings)<br>
            - Review (to leave feedback)<br>
            - Campsite (to associate reviews)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">SearchFilterManager</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Accept search parameters (dates, guest count, geographic radius)<br>
            - Request filtered campsite lists based on attributes and location<br>
            - Request availability checks for filtered campsites
        </td>
        <td>
            - Campsite (to filter attributes)<br>
            - GeoLocationService (to filter by radius)<br>
            - AvailabilitySchedule (to filter by dates)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Reservation</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain its own reservation ID, entrant ID, campsite ID, dates, and status<br>
            - Provide access to details of this individual reservation<br>
            - Maintain valid transitions of its own reservation status (Offered, Confirmed, Declined, Cancelled, Rejected)
        </td>
        <td>
            - Entrant (the user holding the reservation)<br>
            - Campsite (the location being reserved)<br>
            - DatabaseManager (to sync status updates)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">AvailabilitySchedule</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain booked and blocked date ranges for a specific campsite<br>
            - Provide availability status for requested date ranges
        </td>
        <td>
            - Reservation (to check dates against confirmed bookings)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">BookingService</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Coordinate availability checks against existing reservations<br>
            - Validate candidate booking dates and enforce eligibility
        </td>
        <td>
            - Campsite (to check rules)<br>
            - AvailabilitySchedule (to coordinate dates)<br>
            - Reservation (to confirm or cancel bookings)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Notification</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain recipient, content, type, timestamp, and status<br>
            - Provide its notification details<br>
            - Maintain its own read/status information
        </td>
        <td>
            - User (to reference the recipient)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Review</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain star rating, written feedback, and timestamp<br>
            - Maintain association with the targeted campsite and the authoring entrant
        </td>
        <td>
            - Entrant (the author)<br>
            - Campsite (the target)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">DeviceAuthManager</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Fetch or generate the persistent hardware UUID for the device<br>
            - Provide device identity to the system to authenticate the user session
        </td>
        <td>
            - User (to link the device ID to a profile)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">GeoLocationService</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Compute distances between user device coordinates and campsites<br>
            - Filter and return campsite listings within a specified geographic radius
        </td>
        <td>
            - Campsite (to read coordinate data)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">QRCodeHandler</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Generate QR bitmap images embedding campsite deep-link data<br>
            - Decode scanned QR codes to extract target campsite identifiers
        </td>
        <td>
            - Campsite (to encode/decode specific listing IDs)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">CSVExporter</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Format reservation metadata (Dates, Campsite, Status) into CSV rows<br>
            - Save the resulting CSV file to local device storage
        </td>
        <td>
            - Reservation (to read the booking data)
        </td>
    </tr>
</table>

## US 02
<table>
    <tr>
        <th colspan="2">CampsiteOwner</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain associations with campsites owned by the user<br>
            - Provide ownership information needed by authorized workflows
        </td>
        <td>
            - Campsite (to link properties)<br>
            - Lottery (to manage events for properties)<br>
            - Message (to communicate with entrants)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Campsite</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain campsite attributes, description, location, capacity, and relevant rules<br>
            - Maintain campsite ownership information<br>
            - Own the campsite's bookable dates and scheduling restrictions<br>
            - Provide campsite details needed by other workflows
        </td>
        <td>
            - CampsiteOwner (to verify ownership)<br>
            - AvailabilitySchedule (to handle date constraints)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Lottery</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain registration period, lottery status, and selection rules<br>
            - Reference one or more participating campsites<br>
            - Own and consult the associated waiting list<br>
            - Maintain winner entrant IDs and their selection/response statuses
        </td>
        <td>
            - Campsite (to link the event to a property)<br>
            - WaitingList (to hold the entrants)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">LotteryManager</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Detect closed registration windows and trigger lottery selections<br>
            - Coordinate win/loss alert delivery based on draw results<br>
            - Trigger replacement winner draws when initial winners decline or expire
        </td>
        <td>
            - Lottery (to read rules and trigger state changes)<br>
            - WaitingList (to execute the draw against the pool)<br>
            - Notification (to dispatch alerts)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">WaitingList</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain the pool of registered entrants for a specific lottery<br>
            - Enforce maximum capacity rules if configured by the owner<br>
            - Prevent duplicate entries<br>
            - Provide the candidate pool for winner selection
        </td>
        <td>
            - Entrant (the users in the pool)<br>
            - LotteryManager (to provide candidates for the draw)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Message</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain sender, recipient, associated reservation, content, and timestamp<br>
            - Provide message details for audit logging
        </td>
        <td>
            - User (to link sender and receiver)<br>
            - Reservation (to link the context of the message)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">ImageService</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Handle image uploads for user profiles and campsite banners<br>
            - Provide public image URIs/references to the UI
        </td>
        <td>
            - User (for profile avatars)<br>
            - Campsite (for promotional banners)
        </td>
    </tr>
</table>

## US 03
<table>
    <tr>
        <th colspan="2">Administrator</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Maintain administrative access and identity<br>
            - Provide identity verification for system moderation workflows
        </td>
        <td>
            - User (to remove profiles)<br>
            - Campsite (to remove listings)<br>
            - ImageService (to remove media)
        </td>
    </tr>
</table>