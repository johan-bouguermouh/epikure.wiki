# API Routes Documentation

## POur télécharger la première version
https://chat.google.com/room/AAAAsM1qITk/N8hBra9bJoc/N8hBra9bJoc?cls=10

## Users
### Add User
- **Method:** POST
- **URL:** `http://localhost:3000/user`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "email": "johanGuest@mail.fr",
      "password": "Johan123!best",
      "guestUuid": "40030390-f4af-4dab-98b4-7f8e5d48da05"
    }
    ```
- **Additional Info:**
    ```markdown
    ### Pour enregistrer un Farmer :
    ```json
    {
      "email": "johanFarmer@mail.fr",
      "password": "Johan123!best",
      "isFarmer": true
    }
    ```
    ---
    
    ### Pour enregistrer un guest
    ```json
    {
      "email": "johanGuest@mail.fr",
      "password": "Johan123!best",
      "guestUuid": "40030390-f4af-4dab-98b4-7f8e5d48da05"
    }
    ```
    ```

## Farmer
### Get info farmer
- **Method:** POST
- **URL:** `http://localhost:3000/farmer/info`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "denomination": "les paniers marseillais",
      "siretorSiren": "50367137200012"
    }
    ```

### Get all farmer
- **Method:** GET
- **URL:** `http://localhost:3000/farmer`
- **Expected Response Type:** JSON

### Add farmers
- **Method:** POST
- **URL:** `http://localhost:3000/farmer`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "userId": 1,
      "siretNumber": "50367137200012",
      "sireneNumber": "503671372",
      "socialReasonName": "LES PANIERS MARSEILLAIS",
      "address": "CITE DES ASSOCIATIONS BOITE 199 93 VOIE LA CANEBIERE 13001 MARSEILLE",
      "zipCode": "13001",
      "city": "MARSEILLE",
      "isBio": true,
      "managerLastName": "Bouguermouh",
      "managerFirstName": "Johan",
      "publicName": "La Famille Bouguermouh",
      "avatarUrl": "https://www.boredpanda.com/blog/wp-content/uploads/2018/12/ai-image-generation-fake-faces-people-nvidia-5c18b20b472c2__700.jpg",
      "bannerUrl": "https://img.freepik.com/premium-photo/portrait-senior-hardworking-farmer-generator-by-ai_911060-48332.jpg",
      "shortDescription": "Nous sommes une famille cultivant la terre de génération en génération",
      "description": "Dans le doux murmure des champs, nous trouvons notre raison d'être. Ensemble, nous embrassons la terre, chaque grain de sable, chaque brin d'herbe, comme un précieux trésor. Nos mains caressent la vie naissante, nos cœurs battent à l'unisson avec le rythme des saisons. Dans l'harmonie de l'agriculture raisonnée, nous célébrons la générosité de la nature, respectant chaque créature, chaque goutte de rosée. Nous semons avec espoir, nous récoltons avec gratitude, bénissant le sol fertile qui nourrit nos rêves. Ici, l'amour de la terre et la passion de cultiver s'unissent pour créer un avenir lumineux et prospère, empreint de respect et de tendresse.",
      "latitude": 43.298128,
      "longitude": 5.381708
    }
    ```

### Update products Farmers
- **Method:** PUT
- **URL:** `http://localhost:3000/farmer/products`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "farmerId": 1,
      "productIds": [1, 2]
    }
    ```

### Get public info farmer
- **Method:** GET
- **URL:** `http://localhost:3000/farmer/public/7`
- **Expected Response Type:** JSON

### Get Farmer products
- **Method:** GET
- **URL:** `http://localhost:3000/farmer/31/products`
- **Expected Response Type:** JSON

### Get farmer places
- **Method:** GET
- **URL:** `http://localhost:3000/farmer/31/places`
- **Expected Response Type:** JSON

## Category-product
### Add category product
- **Method:** POST
- **URL:** `http://localhost:3000/category-product`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "name": "Fruit"
    }
    ```

## Product
### Add product
- **Method:** POST
- **URL:** `http://localhost:3000/product`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "name": "tomate",
      "description": "Rond et savoureux, il fait partie des fruits et légumes d’été préférés des Français. Il se consomme aujourd’hui surtout comme un fruit, mais agrémente également des préparations salées.",
      "categoryProductId": 1,
      "harvestStartMounth": 6,
      "harvestEndMounth": 9,
      "thumbnail": "https://www.lesfruitsetlegumesfrais.com/media/lfm-media/Produits/Produit/Melon-descrip.jpg",
      "urlBannerImage": "https://www.lesfruitsetlegumesfrais.com/media/lfm-media/Produits/Produit/Melon-banniere.jpg",
      "conservationTime": 6,
      "nutriscore": [
        {
          "name": "Provitamine A Béta-carotène",
          "value": "2500 µg"
        },
        {
          "name": "Vitamine B9",
          "value": "58,90 µg"
        },
        {
          "name": "Potassium",
          "value": "380 mg"
        }
      ]
    }
    ```

### Get all products
- **Method:** GET
- **URL:** `http://localhost:3000/product`
- **Expected Response Type:** JSON

## Place
### Create Place
- **Method:** POST
- **URL:** `http://localhost:3000/place`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "placeId": "ChIJVVXJBm_HyRIR9vTxQyCCA0U",
      "farmerIds": [1]
    }
    ```

### Get Auto-complete
- **Method:** GET
- **URL:** `http://localhost:3000/place/auto-complete/?input="Biocoop La Joliette 13002 Marseille"&location=43.3091364,5.376953`
- **Expected Response Type:** JSON

### Get detail place
- **Method:** GET
- **URL:** `http://localhost:3000/place/details/ChIJF2VVV3vAyRIRRp89Ox47fgo`
- **Expected Response Type:** JSON

## Command
### Add new command
- **Method:** POST
- **URL:** `http://localhost:3000/command`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "farmerId": 1,
      "startedDate": "2024-07-18T20:48:00.000Z",
      "productIds": [1, 2],
      "placeIds": [2]
    }
    ```

### Get command by places
- **Method:** GET
- **URL:** `http://localhost:3000/command/place/1`
- **Expected Response Type:** JSON

### Get Commands by farmer
- **Method:** GET
- **URL:** `http://localhost:3000/command/farmer/1`
- **Expected Response Type:** JSON

### Get command by id
- **Method:** GET
- **URL:** `http://localhost:3000/command/1`
- **Expected Response Type:** JSON

### Get all command
- **Method:** GET
- **URL:** `http://localhost:3000/command/`
- **Expected Response Type:** JSON

## Guest
### Insert new guest
- **Method:** POST
- **URL:** `http://localhost:3000/guest`
- **Expected Response Type:** JSON
- **Request Body:**
    ```json
    {
      "uuid": "40030390-f4af-4dab-98b4-7f8e5d48da05"
    }
    ```

### Get all uuid
- **Method:** GET
- **URL:** `http://localhost:3000/guest`
- **Expected Response Type:** JSON

### Find One Guest
- **Method:** GET
- **URL:** `http://localhost:3000/guest/40030390-f4af-
