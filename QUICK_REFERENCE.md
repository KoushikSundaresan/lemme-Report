# 🚀 Quick Reference Card

## Generate Sample Data (Copy-Paste Ready)

### JavaScript Console Method
```javascript
// 1. Open Browser Console (F12)
// 2. Paste this function:

function generateReport(category, subcategory, city) {
    const cities = {
        delhi: {lat: 28.6139, lng: 77.2090},
        mumbai: {lat: 19.0760, lng: 72.8777},
        bangalore: {lat: 12.9716, lng: 77.5946},
        kolkata: {lat: 22.5726, lng: 88.3639},
        chennai: {lat: 13.0827, lng: 80.2707},
        hyderabad: {lat: 17.3850, lng: 78.4867},
        pune: {lat: 18.5204, lng: 73.8567},
        ahmedabad: {lat: 23.0225, lng: 72.5714},
        jaipur: {lat: 26.9124, lng: 75.7873},
        noida: {lat: 28.5355, lng: 77.3910}
    };
    
    const priorityMap = {
        safety: 'Critical',
        infrastructure: subcategory === 'open_drainage' || subcategory === 'broken_traffic_signals' ? 'High' : 'Medium',
        waste: 'Medium',
        community: 'Medium',
        services: subcategory === 'electricity_outage' ? 'High' : 'Medium',
        digital: 'Low'
    };
    
    const statusMap = {
        safety: 'Pending Investigation',
        infrastructure: 'Reported to Municipality',
        waste: 'Reported to Sanitation Dept',
        community: 'Acknowledged',
        services: 'Reported to Municipality',
        digital: 'Acknowledged'
    };
    
    return {
        id: crypto.randomUUID(),
        category: category,
        subcategory: subcategory,
        description: `Report about ${subcategory.replace(/_/g, ' ')} issue in ${city}. Needs immediate attention.`,
        photo: null,
        location: cities[city.toLowerCase()],
        timestamp: Date.now() - Math.floor(Math.random() * 86400000 * 7), // Random within last week
        contactName: Math.random() > 0.5 ? 'Anonymous' : `Reporter ${Math.floor(Math.random() * 100)}`,
        contactEmail: Math.random() > 0.7 ? `user${Math.floor(Math.random() * 100)}@example.com` : null,
        priority: priorityMap[category],
        status: statusMap[category]
    };
}

// 3. Generate reports:
const report1 = generateReport('safety', 'sexual_harassment', 'delhi');
const report2 = generateReport('infrastructure', 'potholes', 'mumbai');
const report3 = generateReport('waste', 'garbage_not_collected', 'bangalore');

// 4. View generated JSON:
console.log(JSON.stringify([report1, report2, report3], null, 4));

// 5. Or generate 10 random reports:
const categories = {
    safety: ['sexual_harassment', 'stalking', 'unsafe_dark_zone', 'suspicious_person'],
    infrastructure: ['potholes', 'open_drainage', 'damaged_sidewalks', 'streetlight_not_working'],
    waste: ['garbage_not_collected', 'illegal_dumping', 'overflowing_trash_bins'],
    community: ['noise_complaints', 'illegal_parking', 'vandalism_graffiti'],
    services: ['electricity_outage', 'water_contamination', 'bus_stop_issues'],
    digital: ['broken_signboards', 'wrong_map_information', 'incorrect_naming']
};

const cities = ['delhi', 'mumbai', 'bangalore', 'kolkata', 'chennai', 'hyderabad', 'pune', 'ahmedabad', 'jaipur', 'noida'];

const bulkReports = Array(10).fill(null).map(() => {
    const category = Object.keys(categories)[Math.floor(Math.random() * 6)];
    const subcategory = categories[category][Math.floor(Math.random() * categories[category].length)];
    const city = cities[Math.floor(Math.random() * cities.length)];
    return generateReport(category, subcategory, city);
});

console.log(JSON.stringify(bulkReports, null, 4));
```

---

## Category → Subcategory Quick Map

```
safety
├─ sexual_harassment
├─ stalking
├─ threatening_behaviour
├─ verbal_abuse
├─ public_intoxication
├─ domestic_violence
├─ suspicious_person
└─ unsafe_dark_zone

infrastructure
├─ potholes
├─ open_drainage
├─ damaged_sidewalks
├─ streetlight_not_working
├─ broken_traffic_signals
├─ water_leakage
├─ low_water_pressure
├─ sewage_overflow
├─ road_construction_debris
└─ fallen_trees

waste
├─ garbage_not_collected
├─ overflowing_trash_bins
├─ illegal_dumping
├─ dead_animals
├─ mosquito_breeding
├─ public_toilet_issues
└─ sewage_smell

community
├─ noise_complaints
├─ public_nuisance
├─ illegal_parking
├─ vandalism_graffiti
├─ street_vendors_blocking
├─ begging_zones
└─ fire_hazard_behaviour

services
├─ electricity_outage
├─ internet_outage
├─ water_contamination
├─ bus_stop_issues
├─ broken_public_benches
└─ non_functioning_public_facilities

digital
├─ broken_signboards
├─ wrong_map_information
├─ incorrect_naming
├─ app_portal_malfunction
└─ public_info_kiosk_down
```

---

## Copy-Paste Templates

### Template 1: Safety Report
```json
{
    "id": "PASTE_UUID_HERE",
    "category": "safety",
    "subcategory": "unsafe_dark_zone",
    "description": "Streetlights not working on main road creating unsafe conditions after dark",
    "photo": null,
    "location": { "lat": 28.6139, "lng": 77.2090 },
    "timestamp": 1708890000000,
    "contactName": "Anonymous",
    "contactEmail": null,
    "priority": "Critical",
    "status": "Pending Investigation"
}
```

### Template 2: Infrastructure Report
```json
{
    "id": "PASTE_UUID_HERE",
    "category": "infrastructure",
    "subcategory": "potholes",
    "description": "Large pothole on Ring Road near Sector 18 causing traffic issues",
    "photo": null,
    "location": { "lat": 28.5355, "lng": 77.3910 },
    "timestamp": 1708890000000,
    "contactName": "Rajesh Kumar",
    "contactEmail": "rajesh@example.com",
    "priority": "Medium",
    "status": "Reported to Municipality"
}
```

### Template 3: Waste Report
```json
{
    "id": "PASTE_UUID_HERE",
    "category": "waste",
    "subcategory": "garbage_not_collected",
    "description": "Garbage bins overflowing for 3 days in residential area",
    "photo": null,
    "location": { "lat": 19.0760, "lng": 72.8777 },
    "timestamp": 1708890000000,
    "contactName": "Priya Sharma",
    "contactEmail": null,
    "priority": "Medium",
    "status": "Reported to Sanitation Dept"
}
```

---

## UUID Generator (One-Liner)
```javascript
crypto.randomUUID()
// Example output: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

## Timestamp Generator
```javascript
// Current time
Date.now()

// Specific date
new Date('2024-02-25').getTime()

// Random past week
Date.now() - Math.floor(Math.random() * 604800000)
```

---

## City Coordinates (Copy-Paste)

```javascript
const cities = {
    delhi: { lat: 28.6139, lng: 77.2090 },
    mumbai: { lat: 19.0760, lng: 72.8777 },
    bangalore: { lat: 12.9716, lng: 77.5946 },
    kolkata: { lat: 22.5726, lng: 88.3639 },
    chennai: { lat: 13.0827, lng: 80.2707 },
    hyderabad: { lat: 17.3850, lng: 78.4867 },
    pune: { lat: 18.5204, lng: 73.8567 },
    ahmedabad: { lat: 23.0225, lng: 72.5714 },
    jaipur: { lat: 26.9124, lng: 75.7873 },
    noida: { lat: 28.5355, lng: 77.3910 }
};
```

---

## Priority → Color Map
- 🔴 **Critical** = Red (#ef4444) → Safety issues
- 🟠 **High** = Orange (#f59e0b) → Major infrastructure
- 🟢 **Medium** = Green (#10b981) → Waste, community
- 🔵 **Low** = Blue (#6366f1) → Digital, minor issues

---

## Workflow for Testing on GitHub Pages

1. **Generate Data Locally**
   ```javascript
   // In browser console
   showJSONData()
   ```

2. **Copy JSON**
   - Click "Copy to Clipboard" button

3. **Update data.json**
   ```bash
   # Replace file contents
   # Commit and push
   git add data.json
   git commit -m "Update sample data"
   git push
   ```

4. **Test on GitHub Pages**
   - Wait 1-2 minutes
   - Visit your site
   - Check console for load message

---

## Common Mistakes to Avoid

❌ **Don't:** Use duplicate IDs
✅ **Do:** Generate new UUID for each report

❌ **Don't:** Mix up category/subcategory
✅ **Do:** Refer to DATA_SCHEMA.md

❌ **Don't:** Use coordinates outside valid range
✅ **Do:** Lat: -90 to 90, Lng: -180 to 180

❌ **Don't:** Forget to export after testing
✅ **Do:** Click export button after submitting

---

## Need More Reports?

**Use AI:**
```
Prompt: "Generate 20 LemmeReport JSON entries using the schema in DATA_SCHEMA.md with varied Indian city locations and realistic descriptions"
```

**Use the App:**
1. Submit reports through the form
2. Click "Export Report Data (JSON)"
3. Replace data.json contents
4. Refresh to see new data

---

**Pro Tip:** Keep DATA_SCHEMA.md open while generating sample data for quick reference!
