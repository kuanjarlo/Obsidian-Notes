```mermaid 
flowchart TD 
    Start["Hello, maayong gabii. Quick question lang unta... kinsa ang usually nag handle sa operations or sa booking system diha sa inyoha?"]
    
    Start -->|Gives name| NameCheck["Ahh okay, naa ba sila karon? or day-off nila?"]
    Start -->|"Why? / Para unsa ni?"| GatekeeperPushback["This is JC, nag-reach out ko sa mga facilities in Cebu about sa ilang booking setup para ma-lessen ang manual work. Kinsa ang best person kastorya ani?"]
    
    GatekeeperPushback -->|Gives name| NameCheck
    GatekeeperPushback -->|"Mamaligya ka? / We're not interested"| SurveyDeflection["No worries, dili ko mamaligya ron. Nag-survey ra ko unsa kasagaran gamit sa mga courts. Kinsa inyo head para ma-note nako?"]
    
    NameCheck -->|"Wala (Not available)"| AskTime["Okaayy, mga what time man usually pinaka nindot na i-timing ug tawag para dili nako siya ma-istorbo?"]
    NameCheck -->|"Yes (Available)"| AskTransfer["Sige, pwede pa-connect kadiyot? Mo-ask lang ko'g usa ka pangutana."]
    
    AskTime -->|Provides Time| ConfirmTime["Sige, salamat kaayo! Tawag lang ko ugma around [Time]."]
    AskTime -->|"Refuses / I-email/Viber lang"| AskEmail["Sige way problema. Unsa ang best email or Viber na ma-basa niya dayon para dili nako ma-samok inyong front desk?"]
    
    AskTransfer -->|"Transfers Call (DM Picks Up)"| DmPitch["Hey [Name], JC here. Kabalo ko out of nowhere ni nga tawag... if you have 30 seconds, I'll tell you exactly why I called. If not relevant, u can hang up. Fair?"]
    AskTransfer -->|Gatekeeper Blocks Transfer| BlockedTransfer["Ah sige, nag-busy pa guro. Unsa oras nindot i-tawag balik ugma?"]
    
    DmPitch -->|Go Ahead| DmPain["I build booking systems for venues. When you have peak hours, how much of your staff's time is eaten up manually confirming slots over chat?"]
    DmPitch -->|"No / Busy"| DmReschedule["Sige, what's a better time to catch you tomorrow?"]
    
    DmPain -->|"Answers (Identifies Pain)"| DmClose["Are you looking to automate that, or are you comfortable keeping it manual?"]
```