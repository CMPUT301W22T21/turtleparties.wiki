# UML Diagram







***
# CRC Representation

Class: Owner  
Collaborator: Database, LocationManager, Player  
Responsibility: Manage database, manage players, moderate database if needed  

Class: Player  
Collaborator: LoginManager, Scorer, CameraManager, LocationManager  
Responsibility: Allow for new qr to be scanned, keep track of statistics, ask for permission to store sensitive data  

Class: Profile  
Collaborator: Database, Player  
Responsibility: Display player statistics, Allow for searching of other players, Display other players profiles  

Class: LoginManager  
Collaborator: Player, Database  
Responsibility: Login user, retrieve user data, verify login requests  

Class: Database  
Collaborator: LoginManager, Player, Scorer  
Responsibility: Manage user info, keep track of players scores, keeps track of all players  

Class: Scorer  
Collaborator: Database,  
Responsibility: Manage scores, verify placements in rankings  

Class: Leaderboard  
Collaborator: Scorer, Database, Player  
Responsibility: Place player in his ranking on leaderboard, show other players standings, see different statistics about player rankings  

Class: Map  
Collaborator: Database, Geolocation  
Responsibility: Keep track of player current location, Display location on map, Show location of other QR codes  

Class: Geolocation  
Collaborator: Map, Database, QRManager  
Responsibility: store location of QR code, Manage location data, Place coordinates on map  

Class: QRManager  
Collaborator: QRCode, Scorer, Geolocation  
Responsibility: Analyze how many points a QR code is worth, send Score to Scorer  

Class: QRCode  
Collaborator: CameraManager, QRManager  
Responsibility: Get data from QR code that is scanned, send data to be scored  

Class: QRCodeGenerator  
Collaborator: Player, Database, LoginManager  
Responsibility: Login player with QR code, generate QR code for login  

Class: CameraManager  
Collaborator: QRCode, Map  
Responsibility: Process photo, find QR code in photo, Save photo if required  

Class: Photo  
Collaborator: CameraManager, Database  
Responsibility: Take picture if required, scan QR Code  





***
