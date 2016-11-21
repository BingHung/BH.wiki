- Apple ID > App can be install on iPhone or iPad (after Xcode7)
- If you want to use iCloudKit Service , you have to apply Apple developer Plan ($99 US / per year)

# prepare to install App on your iPhone

- apply Development Certification
- Create App (App ID)
- set your develop device
- build App (Provisioning Profile)

- In iOS , each App has its number signature , Apple will know you are the App user or not
- Apple only release digital certification to developer that apply develop plan , that you can avoid not authorize developer to release the App.
- iOS has two Digital certificates 
 - Developer (If you want to execute on realistic device)
 - Distribution (If you want to update to App store)

# Adding developer account in Xcode

- project navigation bar > Targets > Team > Add an account > key in your Apple ID > Add

# Check your bundle ID

- Bundle ID is to tag an App (unique) 
- DNS reverse format to name it

# Create Provisioning Profile

- Connect iOS device to your Mac
 - If it is not qualified > (e.g.  Not satisfy "deployment target" > update your iOS device)
 - If you are in the team already > Click Fix Issue Button 