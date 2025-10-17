# TODO: Remove PHP Server Dependency for Admin Login

## Steps to Complete
- [x] Modify handleSubmit in Login.jsx to add local check for admin credentials ('admin@gsm.gov.ph' and 'admin123')
- [x] If admin credentials match, simulate login success by calling onLoginSuccess with mock user data
- [x] If not admin, proceed with existing axios call to PHP server
- [ ] Test admin login to ensure direct redirect to landing page
- [ ] Test non-admin login to ensure server call still works
