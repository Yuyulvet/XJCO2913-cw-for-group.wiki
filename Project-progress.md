| Project Responsible                                                   | Person in Charge |Completed|
|-----------------------------------------------------------------------|------------------|---------|
| Design the website structure using Vue components                     | Yu Jinghao       |✅       |
| Apply for the Gaode API connection to the backend port                | Yu Jinghao       |✅       |
| Built authentication system using JWT with Spring Security            | Yu Jinghao       |✅       |
|Use stabilization to handle input events                               | Yu Jinghao       |✅       |
|Consider using v-model.lazy.                                           | Yu Jinghao       |❌       |
| Implement BCrypt encryption for password security                     | Yuan Rui         |✅       |
| Achieve distributed session management through Redis                  | Yuan Rui         |✅       |
| Bridge API alignment using Swagger documentation                      | Yuan Rui         |✅       |
|Add device reservation functionality                                   | Yuan Rui         |❌       |
|Develop payment system                                                 | Yuan Rui         |❌       |
| Test core tool functions, Pinia Store and Vue components              | Lu Yulin         |✅       |
| Test application flow, boundary conditions and exceptions             | Lu Yulin         |✅       |
| Implement Jest for automated CI/CD testing                            | Lu Yulin         |✅       |
|Add time zone conversion and internationalization test cases           | Lu Yulin         |❌       |
|Add the test command to the GitHub Actions pipeline                    | Lu Yulin         |✅       |
|Perform stress tests on high frequency API calls and big data rendering| Lu Yulin         |❌       |
|Implement Cypress end-to-end testing to cover full user workflows      | Lu Yulin         |❌       |
|Use axios-mock-adapter to mock backend APIs for reliable testing       | Lu Yulin         |❌       |
| Conduct market research and user demand analysis                      | Zhan Jiachen     |✅       |
| Investigate similar products and formulate plans                      | Zhan Jiachen     |✅       |
| Present development progress and prepare PPTs                         | Zhan Jiachen     |✅       |
| Maintain group meeting records using Wiki                             | Li Qifeng        |✅       |
| Document development process using Wiki                               | Li Qifeng        |✅       |
| Design textual content for the application                            | Li Qifeng        |✅       |

---

### Completed & Pending Items  

**Frontend Development (Yu Jinghao)**  
✅ **Completed:**  
- Partially resolved frontend interface matching bugs  
- Optimized UI layout and map positioning accuracy  
- Enhanced user interaction experience  
- Added "Instant Rental" and "In-Store Rental" modes  
- Improved electric scooter status descriptions  

---

**Backend Development (Yuan Rui)**  
✅ **Completed:**  
- Fixed persistent backend server connection failures  
- Integrated user authentication module  
- Resolved Vue3/Vue2 compatibility issues affecting database communication  
- Implemented user registration, login, and console access  
- Passed basic functional testing  

⏳ **Pending:**  
- API integration for advanced features (vehicle dispatch, order processing)  

---

**Quality Assurance (Lu Yulin)**  

✅ **Completed Testing Coverage:**  
1. **Login.vue**  
   - Form validation (empty inputs → error prompts)  
   - Login API calls and redirection logic  
2. **ScooterMap.vue**  
   - Map initialization, scooter list rendering  
   - Low-battery rental button disabling  
3. **PaymentHistory.vue**  
   - Tab switching (orders/subscriptions)  
   - Payment status labels and pagination  
4. **Profile.vue**  
   - Edit mode toggle, password/phone validation  
5. **Register.vue**  
   - User/admin registration type switching  
   - Password matching validation  

⏳ **Pending Issues & Optimization:**  
1. **Login.vue**  
   - Incomplete ElMessage simulation (network error scenarios missing)  
   - Lack of 401/500 error response tests  
2. **ScooterMap.vue**  
   - Untested marker click events and popup logic  
   - Missing AMap data loading mocks  
3. **PaymentHistory.vue**  
   - Untested payment details popup  
   - Missing subscription cancellation confirmation tests  
4. **Profile.vue**  
   - Unverified API save success/failure scenarios  
5. **Register.vue**  
   - Uncovered admin invite code validation  
6. **General**  
   - Core logic test coverage: 78% (pending improvement)  
   - AMap dependency stability risks  
   - Incomplete API simulations (e.g., ScooterMap data loading)  

⏳ **Pending Optimization Plan:**  
- Implement axios-mock-adapter for unified API mocking  
- Add boundary condition tests (invalid emails, long usernames)  
- Develop Cypress E2E tests for core workflows  
- Enhance interactive element testing (popups, map operations)  