<h3>1. User Authentication &amp; Profile</h3>

Feature | Detailed Description | Remarks / Acceptance Criteria
-- | -- | --
UoA Email Login | Authenticate via Google OAuth; only allow emails ending in @auckland.ac.nz or corresponding UPIs. | Successfully retrieve basic user info (Name, Email, UPI) upon login.
Auto-Credit Reward | New users receive a one-time 1,000-point bonus automatically upon successful registration. | Point changes must be recorded in the credit transaction history.
My Listings (Resources/Items) | Users can view a list of all study materials and marketplace items they have uploaded/posted. | Supports "Edit" or "Delete" operations for each listing.
Profile Display | Display user avatar (fetched from Default avatar), name, and current credit balance. | Credit balance must update in real-time.


***


<h3>2. Course Hub</h3>

Feature | Detailed Description | Remarks / Acceptance Criteria
-- | -- | --
Course Search | Supports fuzzy search by course code (e.g., CS732) or course name. | Results displayed in a list format, each including code and title.
Course Detail Page | A dedicated page for each course displaying basic info (sourced from UoA Course Outlines or manual entry). | Includes two sections:Related Materials (notes/slides uploaded by users) , Linked Marketplace Items (textbooks/guides for this course) |   |  


***

<h3>3. Material Sharing</h3>

Feature | Detailed Description | Remarks / Acceptance Criteria
-- | -- | --
Material Upload | Users can upload PDF or Docx files, select a mandatory course, and check an "Academic Integrity Statement." | Status is "Pending" (can be simplified to "Live" for MVP, but retain the status field).
Material Download | Users can click a download button while browsing the material list. | Check balance (≥ 500 points default) before allowing download; deduct points upon success.
Course Association | Every material must be linked to a course and filterable on the Course Detail Page. | Select course via search or dropdown during upload.
Credit Audit Log | Every download generates a transaction record (e.g., "-500 for downloading CS701 Notes"). | Log must show timestamp, type (Credit/Debit), and linked content.

***


<h3>4. Campus Marketplace</h3>

Feature | Detailed Description | Remarks / Acceptance Criteria
-- | -- | --
Post Item | Sellers fill in title, description, price (optional), upload 1-3 images, and provide contact info (WeChat/WhatsApp/ phone number). | Item status defaults to "Active" upon posting.
Item List (Feed) | Card view on the home/market page showing images, titles, prices, and seller identifiers (avatar for MVP). | Supports sorting by "Newest First."
Item Detail Page | Click a card to view full details (image carousel, detailed description, seller contact info). | Buyers communicate offline via provided contact info; no in-app chat for MVP.
Edit/Unlist Item | Sellers can edit details or unlist (hide) items via "My Listings." | Unlisted items no longer appear in the public feed.


***

<h3>5. Supporting Features</h3>

Feature | Detailed Description | Remarks / Acceptance Criteria
-- | -- | --
Credit History Page | A dedicated page showing all income/expense records with type, amount, time, and remarks. | Supports pagination (optional).
Soft Delete Mechanism | Materials and items support soft deletion (marked via deleted_at) to hide from public view. | Prevents data inconsistency issues caused by physical deletion.

