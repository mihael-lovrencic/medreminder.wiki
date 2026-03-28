# Frequently Asked Questions

## General

### What is MedReminder?
MedReminder is a web and mobile application designed to help healthcare professionals and caregivers track medicine schedules for multiple patients.

### Is MedReminder free?
Yes, MedReminder is completely free and open source.

### Does MedReminder work offline?
Yes! All your data is stored locally in your browser. However, Google Drive sync requires an internet connection.

### How is my data stored?
- **Web Version**: Data is stored in your browser's localStorage
- **Android App**: Data is stored locally on your device
- **Google Drive**: Optional cloud backup for syncing across devices

## Patients

### Can I manage multiple patients?
Yes! MedReminder is designed specifically for managing multiple patients. Use the patient selector to switch between patients.

### Can I delete a patient?
Yes. Select the patient and click delete. Note: All their medicine data will also be deleted.

### How do I add room numbers?
When adding or editing a patient, there's an optional room number field.

## Medicines

### How do I add a medicine?
1. Select the patient
2. Enter medicine name
3. Add dosage and time
4. Optionally add stock quantity
5. Click "Add Medicine"

### Can I edit a medicine after adding it?
Currently, you need to delete and re-add the medicine to change details.

### Why isn't my medicine showing in "Today"?
The "Today" tab shows only medicines scheduled for the current time or earlier. Use "All Medicines" to see the full schedule.

### What happens when I mark medicine as taken?
- The medicine is marked as administered
- If stock tracking is enabled, the stock decreases by 1
- The action is recorded for the day

## Stock Management

### Do I need to track stock?
No, stock tracking is optional. Leave the stock field empty if you don't want to track inventory.

### How accurate is stock tracking?
Stock decreases by 1 each time you mark medicine as taken. For multiple doses per day, you may need to adjust manually.

### What do the stock colors mean?
- **Green**: Good stock (>10 pills)
- **Yellow**: Low stock (5-10 pills)
- **Red (pulsing)**: Critical stock (≤5 pills)

## Organizations

### What is an organization?
An organization lets you share patient data with team members. Useful for healthcare teams.

### How do I join an organization?
Get the 8-character code from an organization admin and enter it when joining.

### Can I leave an organization?
Yes. Go to Settings and click "Leave Organization".

### Is organization data stored securely?
Data is stored in your browser's localStorage. Use Google Drive sync for cloud backup.

## Technical

### What browsers are supported?
MedReminder works on all modern browsers:
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

### How do I transfer data to a new device?
1. Connect Google Drive on the old device
2. Upload your data
3. On the new device, connect Google Drive
4. Download your data

### My data is not saving. What should I do?
- Check if localStorage is enabled in your browser
- Try clearing browser cache and reloading
- Ensure you're not in private/incognito mode

### The app is slow. How can I improve it?
- Clear old browser cache
- Close unnecessary browser tabs
- Try using Chrome or Firefox

## Contributing

### How can I contribute?
MedReminder is open source! See our [Contributing Guide](Contributing) for details.

### Where is the source code?
The source code is available on [GitHub](https://github.com/mihael-lovrencic/medreminder).

---

Still have questions? [Contact us](Contact)
