# Euphorbiaceae Family Image Classification Project

## A. Project Overview

This project focuses on developing an image classification model for identifying plants from the **Euphorbiaceae family** using digital images. The model is trained on a dataset containing images of different species within this family, grouped into 20 classes. By learning visual features such as leaf shape and arrangement, growth form (tree, shrub, succulent), inflorescence structure (the unique cyathium), and fruit morphology, the model can automatically classify an input image into the correct Euphorbiaceae species.

The purpose of this image classification model is to assist in the accurate and efficient identification of Euphorbiaceae plants. This system can help students, researchers, and the general public recognize these diverse and often confusing species without requiring expert botanical knowledge. It also aims to support applications in education, horticulture, agriculture (identifying crops like Cassava vs. weeds), and safety (recognizing toxic or irritating species like the Sandbox Tree or Asthma Weed).

---

## B. Plant Descriptions and Common Names

### 1. Asthma Weed
**Scientific Name:** *Euphorbia hirta*

<img src="images/Asthma%20Weed.jpg" alt="Asthma Weed" width="300"/>

A small, hairy annual weed common in tropical gardens and roadsides. Its leaves are opposite and often have a purple spot in the center. It produces small, clustered flower heads. In traditional medicine, it's used to treat respiratory conditions like asthma and bronchitis, hence its common name. The milky sap can be a mild skin irritant.

---

### 2. Buddha Belly Plant
**Scientific Name:** *Jatropha podagrica*

<img src="images/Buddha%20Belly%20Plant.jpg" alt="Buddha Belly Plant" width="300"/>

A unique, succulent shrub with a swollen, bottle-shaped base (caudex), which is where it gets its name. It has large, lobed leaves that grow from the top of the stem. It produces clusters of small, bright coral-red flowers on long stalks. It is often grown as an ornamental curiosity in gardens and pots. All parts are toxic if ingested.

---

### 3. Cassava
**Scientific Name:** *Manihot esculenta*

<img src="images/Cassava.jpg" alt="Cassava Plant" width="300"/>

A woody shrub grown extensively as an annual crop in tropical regions for its edible, starchy tuberous roots. It has distinctive palmate leaves (shaped like a hand with fingers) with 5 to 7 lobes. Cassava is a major source of carbohydrates and is processed into products like tapioca, flour, and chips. **Important:** The raw roots and leaves are toxic due to cyanogenic compounds and must be properly cooked or processed before consumption.

---

### 4. Castor Bean
**Scientific Name:** *Ricinus communis*

<img src="images/Castor%20Bean.jpg" alt="Castor Bean Plant" width="300"/>

A fast-growing shrub that can reach tree-like proportions in tropical climates. It is famous for its large, star-shaped leaves with 5-12 deep lobes and serrated edges. The plant produces spiny, red or green seed capsules. The seeds themselves are beautiful, mottled, bean-like, and contain ricin, one of the most potent natural toxins. Castor oil, a laxative and industrial lubricant, is made from the seeds but is safe because the ricin is removed during processing.

---

### 5. Tung Tree
**Scientific Name:** *Vernicia fordii*

<img src="images/Tung%20Tree.jpg" alt="Tung Tree" width="300"/>

A deciduous tree native to China, widely cultivated for tung oil extracted from its seeds. Tung oil is a powerful drying agent used in paints, varnishes, and wood finishes. The tree has large, heart-shaped leaves that are sometimes lobed.

---

### 6. Chinese Tallow Tree
**Scientific Name:** *Triadica sebifera* (formerly *Sapium sebiferum*)

<img src="images/Chinese%20Tallow%20Tree.jpg" alt="Chinese Tallow Tree" width="300"/>

A deciduous tree known for its beautiful autumn colors and waxy seeds. Its leaves are simple, oval, and diamond-shaped, turning brilliant shades of yellow, orange, and red in the fall. The seeds are covered in a white, waxy tallow used historically for making candles and soap. It is considered a highly invasive species in the southeastern United States, where it displaces native vegetation.

---

### 7. Copperleaf
**Scientific Name:** *Acalypha wilkesiana*

<img src="images/Copperleaf.jpg" alt="Copperleaf" width="300"/>

A popular tropical shrub grown almost exclusively for its stunning, colorful foliage. The leaves are large, oval to serrated, and can be variegated in shades of copper, red, pink, purple, green, and white. The small, catkin-like flowers are insignificant compared to the brilliant leaves. It is widely used as a hedge or specimen plant in landscaping.

---

### 8. Candlenut Tree
**Scientific Name:** *Aleurites moluccana*

<img src="images/Candlenut%20Tree.jpg" alt="Candlenut Tree" width="300"/>

A tropical tree native to Southeast Asia and Polynesia. Its oil-rich seeds are strung on skewers and burned like candles—hence the name. The nuts are also used in traditional cooking (after processing to remove toxins). It has large, pale green leaves with white or silvery undersides.

---

### 9. Crown of Thorns
**Scientific Name:** *Euphorbia milii*

<img src="images/Crown%20of%20Thorns.jpg" alt="Crown of Thorns" width="300"/>

A scrambling, succulent shrub native to Madagascar. Its name comes from its thick, thorny stems, which are covered in many sharp, grey spines. It produces small leaves that are mostly found on new growth. The showy parts are actually brightly colored bracts (modified leaves), usually red or pink, which surround the tiny, true flowers. It is a tough, drought-tolerant plant often grown as a houseplant or in dry gardens.

---

### 10. Devil's Backbone
**Scientific Name:** *Euphorbia tithymaloides* (formerly *Pedilanthus tithymaloides*)

<img src="images/Devil%20Backbone.jpg" alt="Devil's Backbone" width="300"/>

A unique succulent shrub with a distinctive, zig-zag shaped stem, which gives it its common name. The leaves are green, oval, and pointed, sometimes with variegated white or pink margins. It produces small, interesting bird-shaped flowers in red or pink bracts. It is a common and easy-to-grow ornamental.

---

### 11. Indian Spurge Tree
**Scientific Name:** *Euphorbia neriifolia*

<img src="images/Indian%20Spurge%20Tree.jpg" alt="Indian Spurge Tree" width="300"/>

A succulent shrub or small tree with thick, fleshy, cactus-like branches. The branches are segmented and bear pairs of sharp thorns. Its leaves are fleshy, smooth, and grow only at the tips of the branches, resembling those of an oleander (Nerium). It is widely used in traditional medicine and as a living fence in its native India due to its formidable thorns and drought tolerance.

---

### 12. Pencil Tree / Pencil Cactus
**Scientific Name:** *Euphorbia tirucalli*

<img src="images/Pencil%20Tree.jpg" alt="Pencil Tree" width="300"/>

A bizarre, succulent shrub or small tree with slender, pencil-like, green branches and no visible leaves. It performs photosynthesis through its green stems. It can grow quite large and forms a dense, twiggy thicket. The milky sap is extremely toxic and a potent skin and eye irritant, capable of causing temporary blindness. It is often grown as an ornamental, sometimes in a "fire-stick" cultivar with red tips.

---

### 13. Poinsettia
**Scientific Name:** *Euphorbia pulcherrima*

<img src="images/Poinsettia.jpg" alt="Poinsettia" width="300"/>

The world's most famous Christmas plant. It is a shrub or small tree native to Mexico, renowned for its bright red and green display. The "flowers" are actually clusters of small, yellow true flowers surrounded by large, leaf-like bracts (modified leaves) which turn brilliant red. Modern cultivars also have pink, white, cream, and marbled bracts. Despite popular myths, it is only mildly toxic if ingested.

---

### 14. Rubber Tree
**Scientific Name:** *Hevea brasiliensis*

<img src="images/Rubber%20Tree.jpg" alt="Rubber Tree" width="300"/>

A tall, deciduous tree that is the world's primary source of natural rubber. Its bark is tapped to collect latex, a milky sap that is processed into rubber. It has trifoliate leaves (three leaflets) and produces small, fragrant flowers. It is native to the Amazon but is now widely cultivated in plantations across tropical Asia and Africa.

---

### 15. Sandbox Tree
**Scientific Name:** *Hura crepitans*

<img src="images/Sandbox%20Tree.jpg" alt="Sandbox Tree" width="300"/>

A massive, tropical American tree often called the "Monkey No-Climb" or "Dynamite Tree." The trunk is covered in sharp, conical spines. It has large, heart-shaped leaves. It is infamous for its pumpkin-shaped fruit, which explodes violently when ripe, splitting into segments and propelling its seeds with great force. All parts are highly toxic.

---

### 16. Snow on the Mountain
**Scientific Name:** *Euphorbia marginata*

<img src="images/Snow%20in%20the%20Mountain%20Plant.jpg" alt="Snow on the Mountain" width="300"/>

An annual herb native to the central United States. It is grown for its attractive foliage; the upper leaves have broad, white margins, giving the plant the appearance of being dusted with snow. The tiny flowers are insignificant. It is often used in gardens for its cooling effect and as a cut flower. Its milky sap, like other Euphorbias, can be a skin irritant.

---

### 17. Spicy Jatropha
**Scientific Name:** *Jatropha integerrima*

<img src="images/Spicy%20Jatrpoha.jpg" alt="Spicy Jatropha" width="300"/>

A shrub or small tree that is a popular ornamental in tropical landscapes. It is valued for its long blooming season, producing clusters of small, vibrant red, pink, or magenta flowers throughout the year. The leaves are oval, sometimes with a fiddle-shaped or lobed base. It is drought-tolerant and attracts butterflies.

---

### 18. Wild Poinsettia
**Scientific Name:** *Euphorbia cyathophora* (or *Euphorbia heterophylla*)

<img src="images/Wild%20Poinsettia.jpg" alt="Wild Poinsettia" width="300"/>

An annual weed resembling a smaller, wild version of the poinsettia. Like its famous relative, the color comes from red (or sometimes orange or yellow) bracts at the top of the plant. It is a common weed in disturbed areas, fields, and gardens. It is native to tropical America.

---

### 19. Parasol Leaf
**Scientific Name:** *Macaranga tanarius*

<img src="images/Parasol%20Leaf%20%20Tree.jpg" alt="Parasol Leaf Tree" width="300"/>

A small, fast-growing tree commonly found in coastal and secondary forests in Southeast Asia and the Pacific. It has very large, rounded, shield-shaped leaves (peltate) that resemble a parasol or umbrella, which is where it gets its name. The leaves are often used as natural wrapping material. It is a pioneer species, quickly colonizing open areas.

---

### 20. Barbados Nut
**Scientific Name:** *Jatropha curcas*

<img src="images/Barbados%20Nut.jpg" alt="Barbados Nut" width="300"/>

A drought-resistant shrub or small tree cultivated for its oil-rich seeds, which can be processed into biodiesel. It has lobed leaves and produces clusters of small greenish-yellow flowers. All parts are toxic if ingested.

---

## C. Model Training Details

The model was trained using the following hyperparameters, chosen to balance learning efficiency and model performance:

- **Epochs = 50**  
  I chose 50 because fewer epochs result in low accuracy (underfitting), while more epochs can lead to overfitting where the model memorizes the training data instead of learning generalizable features.

- **Batch size = 16**  
  A batch size of 16 allows the model to learn carefully by updating weights more frequently. Larger batch sizes make training faster but can cause the model to miss important details and generalize poorly.

- **Learning rate = 0.001**  
  This learning rate provides a small, controlled step size that works well for image classification tasks. A rate that is too high can make the model unstable and fail to converge, while a rate that is too low makes the model learn very slowly or get stuck in local minima.

- **Number of images per class ≥ 250**  
  The dataset contains at least 250 images for each of the 20 plant species, ensuring sufficient data for the model to learn distinguishing visual features effectively.

<img src="images/Training%20Model.png" alt="Training Settings" width="300"/>

---

## D. Model Evaluation

The model's performance was evaluated using a separate test dataset. Below are the key evaluation metrics and visualizations:

<img src="images/Overall%20Acurracy.png" alt="Overall Model Accuracy" width="300"/>

---

## E. Model Testing

Below are 10 testing screenshots from the Preview section showing the model's predictions on sample images:

<div style="display: flex; flex-wrap: wrap; gap: 10px; justify-content: center;">
  <img src="1.png" alt="Test Result 1" width="300"/>
  <img src="2.png" alt="Test Result 2" width="300"/>
  <img src="3.png" alt="Test Result 3" width="300"/>
  <img src="4.png" alt="Test Result 4" width="300"/>
  <img src="5.png" alt="Test Result 5" width="300"/>
  <img src="6.png" alt="Test Result 6" width="300"/>
  <img src="7.png" alt="Test Result 7" width="300"/>
  <img src="8.png" alt="Test Result 8" width="300"/>
  <img src="9.png" alt="Test Result 9" width="300"/>
  <img src="10.png" alt="Test Result 10" width="300"/>
</div>


Exported Teachable Machine model files
https://drive.google.com/file/d/1qLwNpm_uWzliVEBepKfUeh1GaJwHA5Pl/view?usp=sharing


Dataset Screenshots
<img src="10.png" alt="Test Result 10" width="300"/>

Training Screenshot
<img src="10.png" alt="Test Result 10" width="300"/>
