/**
 * Component: WelcomeScreen
 * Description: Role-aware authenticated landing page.
 * Asset: assets/98687370-bb9f-4b08-9e10-f395d22a580e.svg
 */

import { useQuery } from '@tanstack/react-query'; // Conceptual hook for API calls

export const WelcomeScreen = () => {
  // Node: 4 - Loading state
  // Logic: Call GET /users/me to initialize user context
  const { data: user, isLoading, error } = useQuery({
    queryKey: ['userProfile'],
    queryFn: () => fetch('/users/me').then(res => res.json())
  });

  if (isLoading) {
    return (
      <div className="full-screen-spinner">
        <Spinner />
        <p>Signing you in…</p>
      </div>
    );
  }

  if (error) return <ErrorMessage />;

  return (
    <div className="landing-container">
      {/* Node: 5 - Image Illustration */}
      <aside className="left-column">
        <Illustration src="ai-compliance-platform.svg" />
        <div className="stats-footer">
          <span>500+ Protocols</span> | <span>99% Compliance</span> | <span>3x Faster</span>
        </div>
      </aside>

      <main className="right-column">
        {/* Node: 6 - Welcome Title */}
        <section className="welcome-header">
          <div className="avatar">
            {user.firstName[0]}{user.lastName[0]}
          </div>
          <h1>Welcome back, {user.firstName}</h1>
          
          <div className="role-badges">
            <span className="badge-lilac">
              <Icon name="pencil" /> {user.role}
            </span>
            {user.secondaryRole && (
              <>
                <span>·</span>
                <span className="badge-mint">
                  <Icon name="secondary-role-icon" /> {user.secondaryRole}
                </span>
              </>
            )}
          </div>

          <div className="task-summary">
            <p>
              <b>{user.taskCounts.draftsInProgress}</b> drafts in progress | 
              <b>{user.taskCounts.itemsAwaitingReview}</b> items awaiting your review
            </p>
          </div>
        </section>

        {/* Node: 1 - Continue to Dashboard Button */}
        <button onClick={() => navigate('/dashboard')}>
          Continue to Dashboard
        </button>

        {/* Node: 3 - Notes */}
        <footer className="disclaimer">
          Role permissions are managed by your organization administrator.
        </footer>
      </main>
    </div>
  );
};

// ===== NOTES COVERED =====
// Node 518bd261-ea02-4af3-b7ac-47d36d88a965: Clicking "Continue to Dashboard" navigates to Dashboard.
// Node 850832c9-c315-4ddd-b5c0-b5ce0e61735b: Display "Role permissions are managed by your organization administrator."
// Node f235e85b-4b4d-4656-89eb-650a40769bfa: Full-screen spinner with "Signing you in..." label.
// Node 340b0624-100e-47e5-a995-634d3ecb113e: Left column illustration; footer text "500+ Protocols | 99% Compliance | 3x Faster".
// Node 730f8a6e-051b-429b-be53-7def68f744cd: Avatar (initials), Welcome Title, Role badges (lilac/mint with icons), Task summary (bolded values).

// ORPHAN_FIELD: taskCounts <!-- Used in UI but not explicitly in DATA SCHEMAS entity TASK_SUMMARY -->