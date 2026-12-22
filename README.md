# Medicine Stock Check System

## 1. Problem Analysis
- Community Problem: Small pharmacies run out of medicine or sell expired medicine because they check stock by hand.
- Who is affected: Patients, pharmacists, small clinics.
- Why it exists: No simple system to track stock and expiry dates.
- How solution helps: This system checks each medicine, warns if Low Stock or Near Expiry, and shows a summary.

## 2. Algorithm
1. START
2. Display "Medicine Stock Check System"
3. Ask how many medicines to check
4. FOR each medicine DO:
5. Call Function GetMedicineDetails()
6. Call Function CheckStock()
7. Call Function CheckExpiry()
8. Display result
9. END FOR
10. Display summary
11. END

## 3. Pseudocode
START
  Display "Medicine Stock Check System"
  Input numberOfMedicines
  lowCount = 0
  expiryCount = 0

  FOR i = 1 TO numberOfMedicines DO
    Input medicineName, units, daysToExpiry

    IF units < 5 THEN
      Display medicineName + " : LOW STOCK"
      lowCount = lowCount + 1
    ENDIF

    IF daysToExpiry < 14 THEN
      Display medicineName + " : NEAR EXPIRY"
      expiryCount = expiryCount + 1
    ENDIF

    IF units < 5 AND daysToExpiry < 14 THEN
      Display medicineName + " : LOW STOCK & NEAR EXPIRY"
    ELSE IF units >= 5 AND daysToExpiry >= 14 THEN
      Display medicineName + " : OK"
    ENDIF
  END FOR

  Display "Summary: Low Stock = " + lowCount
  Display "Summary: Near Expiry = " + expiryCount
END

## 4. Modular Design / Functions
- Main Module: Controls the whole program
- GetMedicineDetails(): Collects name, units, days
- CheckStock(): Checks if units < 5
- CheckExpiry(): Checks if days < 14
- DisplaySummary(): Shows final counts

## 5. Logical Design
- Input: medicine name, units, days to expiry
- Processing: Compare units and days with limits
- Output: LOW STOCK, NEAR EXPIRY, OK, Summary
- Decision: IF... ELSE
- Repetition: FOR loop for many medicines
- Modular: Functions above

## 6. Sample Output
- Paracetamol - 3 units, 10 days - LOW STOCK & NEAR EXPIRY
- Vitamin C - 20 units, 100 days - OK

## 7. Technologies
- Flowgorithm, Pseudocode, Flowchart, GitHub

## 8. SDG Alignment
SDG 3 - Good Health and Well-Being

## 9. License
Open source - free to use and improve.
