# Enerlytics yPAD Test Suite

This directory contains comprehensive FoXYiZ yPAD tests for the Enerlytics website, covering authentication, UI, performance, and security testing.

## Test Structure

### y1Plans.csv - Test Plans
Contains 23 test plans covering:
- **Authentication Tests**: Login, invalid login, signup, forgot password, Google OAuth
- **UI Tests**: UI elements, responsive design, accessibility, form validation
- **Navigation Tests**: Protected page access, redirects
- **Performance Tests**: Load times, network requests
- **Security Tests**: XSS protection, SQL injection, HTTPS enforcement, security headers
- **Browser Tests**: Cross-browser compatibility
- **User Experience Tests**: Keyboard navigation, copy/paste functionality

### y2Actions.csv - Test Steps
Detailed step-by-step actions for each test plan:
- **UI Actions**: Browser operations, navigation, form interactions
- **Validation Actions**: Element verification, text assertions
- **Security Actions**: Security checks, vulnerability testing
- **Performance Actions**: Timing measurements, network monitoring
- **Accessibility Actions**: ARIA checks, keyboard navigation

### y3Designs.csv - Test Data
Comprehensive test data organized by type:
- **UI Elements**: XPath selectors for all page elements
- **Test Data**: Email addresses, passwords, test payloads
- **Performance Data**: Timer configurations, thresholds
- **Security Data**: Security test payloads, expected results
- **Browser Data**: Different browser configurations

## Test Categories

### 1. Authentication Tests
- `Ener_Login`: Valid login flow
- `Ener_InvalidLogin`: Invalid credentials handling
- `Ener_SignUp`: User registration flow
- `Ener_ForgotPassword`: Password reset functionality
- `Ener_GoogleOAuth`: Google OAuth integration

### 2. UI/UX Tests
- `Ener_UIElements`: Basic UI element verification
- `Ener_Responsive`: Responsive design testing (mobile, tablet, desktop)
- `Ener_Accessibility`: Accessibility compliance
- `Ener_FormValidation`: Form validation testing
- `Ener_ErrorHandling`: Error message handling
- `Ener_KeyboardNavigation`: Keyboard accessibility
- `Ener_CopyPaste`: Copy/paste functionality

### 3. Navigation Tests
- `Ener_Navigation`: Protected page access and redirects

### 4. Performance Tests
- `Ener_Performance`: General performance testing
- `Ener_LoadTime`: Page load time measurement
- `Ener_NetworkRequests`: Network request optimization

### 5. Security Tests
- `Ener_Security`: General security checks
- `Ener_XSSProtection`: Cross-site scripting protection
- `Ener_SQLInjection`: SQL injection protection
- `Ener_HTTPSEnforcement`: HTTPS enforcement
- `Ener_SecurityHeaders`: Security headers verification

### 6. Browser Compatibility Tests
- `Ener_BrowserCompatibility`: Cross-browser testing (Chrome, Firefox, Safari)

## Running the Tests

### Using FoXYiZ
```bash
# Run all Enerlytics tests
Foxyiz.exe --config yPADs_Enerlytics.json

# Run specific test categories
# Authentication tests
Foxyiz.exe --config yPADs_Enerlytics.json --tags UI

# Security tests
Foxyiz.exe --config yPADs_Enerlytics.json --tags Security

# Performance tests
Foxyiz.exe --config yPADs_Enerlytics.json --tags Performance
```

### Test Output
- **zResults.csv**: Detailed test execution results
- **zDash.html**: Interactive dashboard with test results
- **zLog.txt**: Debug logs and execution details

## Test Data Management

### Design Variations
- **D1**: Primary test data (Chrome browser, standard test cases)
- **D2**: Secondary test data (Firefox browser, alternative scenarios)
- **D3**: Tertiary test data (Safari browser, edge cases)

### Customization
To modify test data:
1. Edit `y3Designs.csv` to update selectors, URLs, or test data
2. Update `y2Actions.csv` to modify test steps
3. Modify `y1Plans.csv` to change test plans or enable/disable tests

## Key Features

### Comprehensive Coverage
- **23 test plans** covering all major functionality
- **200+ test steps** with detailed actions
- **100+ test data points** for various scenarios

### Security Focus
- XSS attack prevention testing
- SQL injection protection verification
- HTTPS enforcement validation
- Security headers verification

### Performance Monitoring
- Page load time measurement
- Network request optimization
- Resource loading efficiency
- Browser performance comparison

### Accessibility Testing
- Keyboard navigation verification
- ARIA label compliance
- Form accessibility
- Screen reader compatibility

### Cross-Browser Support
- Chrome, Firefox, and Safari testing
- Responsive design verification
- Browser-specific behavior validation

## Maintenance

### Updating Selectors
If the website structure changes:
1. Update XPath selectors in `y3Designs.csv`
2. Test with a single plan first
3. Verify all related tests still work

### Adding New Tests
1. Add new plan to `y1Plans.csv`
2. Create corresponding actions in `y2Actions.csv`
3. Add required test data to `y3Designs.csv`
4. Test the new plan individually

### Performance Thresholds
- **Load Time**: 5 seconds maximum
- **Network Requests**: 50 requests maximum
- **Response Time**: 3 seconds for form submissions

## Integration

### CI/CD Pipeline
```yaml
# Example GitHub Actions integration
- name: Run Enerlytics Tests
  run: |
    Foxyiz.exe --config yPADs_Enerlytics.json
    # Parse zResults.csv for test results
```

### Reporting
- HTML dashboard for visual results
- CSV export for integration with test management tools
- Detailed logs for debugging

## Troubleshooting

### Common Issues
1. **Selector Changes**: Update XPath selectors in y3Designs.csv
2. **Timeout Issues**: Increase timeout values in test configuration
3. **Browser Issues**: Verify browser drivers are up to date
4. **Network Issues**: Check internet connectivity and firewall settings

### Debug Mode
```bash
# Run with debug logging
Foxyiz.exe --config yPADs_Enerlytics.json --debug
```

## Support

For issues or questions:
1. Check `zLog.txt` for detailed error information
2. Review test data in `y3Designs.csv`
3. Verify website accessibility
4. Check browser compatibility

---

**Enerlytics yPAD Test Suite**  
Comprehensive testing for the Enerlytics website using FoXYiZ framework

