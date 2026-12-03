import { useEffect, useState } from 'react';

export const useUserContext = () => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Logic: Call GET /users/me
    fetch('/users/me', { method: 'GET' })
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      })
      .catch(err => {
        // Handle 401 or other errors
        setLoading(false);
      });
  }, []);

  return { user, loading };
};