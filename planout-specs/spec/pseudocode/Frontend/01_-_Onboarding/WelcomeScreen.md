/**
 * Component: WelcomeScreen
 * Description: Role-aware authenticated landing page.
 * Asset: assets/98687370-bb9f-4b08-9e10-f395d22a580e.svg
 */

// Node: Loading state (id: f235e85b-4b4d-4656-89eb-650a40769bfa)
// Logic: Trigger GET /users/me on mount.
// State: Show full-screen centered spinner with label "Signing you in…" while loading.
// Notes covered: Full-screen centered spinner with "Signing you in…" label while user context loads.

// Node: Image Illustration (id: 340b0624-100e-47e5-a995-634d3ecb113e)
// Layout: Left column displays AI-powered Informed Consent Form illustration.
// Footer: Copy text "500+ Protocols | 99% Compliance | 3x Faster".
// Notes covered: User should be able to see left column displaying the Image illustration related with AI-powered Informed Consent Form authoring platform for clinical research compliance and efficiency; On below side, there are copy text stating 500+ Protocols | 99% Compliance | 3x Faster.

// Node: Welcome Title (id: 730f8a6e-051b-429b-be53-7def68f744cd)
// Logic: Call GET /users/me.
// UI Elements:
// 1. Avatar: Large circular avatar. If `avatarUrl` is null, render initials (first letter of `firstName` + first letter of `lastName`).
// 2. Welcome Title: "Welcome back, {firstName}".
// 3. User Role: 
//    - Primary role: Lilac badge with pencil icon.
//    - Secondary role: If `secondaryRole` exists, mint-colored badge with icon, separated by "·".
// 4. Task Summary: 
//    - Display summary from TASK_SUMMARY entity.
//    - Fallback text: "{draftsInProgress} drafts in progress" and "{itemsAwaitingReview} items awaiting your review" (values bolded).
// Notes covered: Avatar - large circular avatar rendered from user initials (first letter of first name + first letter of last name); Welcome Title - "Welcome back, {firstName}"; User Role - Primary role displayed in a lilac badge with pencil icon. If secondaryRole exists, a second mint-colored badge is shown with a relevant icon, separated by a "·" divider; Task Summary - Display task summary associated with the user profile. Fallback to sentence stating "{draftsInProgress} drafts in progress" and "{itemsAwaitingReview} items awaiting your review" - both values bolded; Call the profile API to get the details.

// Node: Notes (id: 850832c9-c315-4ddd-b5c0-b5ce0e61735b)
// UI: Display text "Role permissions are managed by your organization administrator."
// Notes covered: Display text "Role permissions are managed by your organization administrator."

// Node: Continue to Dashboard Button (id: 518bd261-ea02-4af3-b7ac-47d36d88a965)
// Action: On click, navigate to Dashboard page.
// Notes covered: Clicking "Continue to Dashboard" button navigates to Dashboard page.