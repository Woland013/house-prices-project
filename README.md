https://dagshub.com/Woland013/house-prices-project

-- House Prices - Advanced Regression Techniques -- 

მოცემული პროექტის ფარგლებში ვიმუშავე kaggle-ის House Prices - Advanced Regression Techniques-ზე. პროექტის მთავარი მიზანია არსებული საცხოვრებელი სახლების მონაცემების გამოყენებით ახალი საცხოვრებელი სახლების ფასების პროგნოზირება.

მონაცემები მოიცავს :

train.csv — შეიცავს როგორც feature-ებს, ასევე target ცვლადს (SalePrice)
test.csv — შეიცავს მხოლოდ feature-ებს, რომლისთვისაც საჭიროა პროგნოზის გაკეთება

მოდელის შეფასება ხდება Kaggle-ზე RMSE მეტრიკის მიხედვით (ლოგარითმულ მასშტაბში).

მიდგომის step-ები :

1. მონაცემთა გაწმენდა (Cleaning)
2. Feature Engineering
3. Feature Selection / ანალიზი
4. სხვადასხვა მოდელების დატესტვა
5. ჰიპერპარამეტრების ოპტიმიზაცია
6. ექსპერიმენტების დალოგვა MLflow-ზე
7. საუკეთესო მოდელის გამოყენება inference-ისთვის

რეპოზიტორიის სტრუქტურა
model_experiment.ipynb — ძირითადი სამუშაო ფაილი, სადაც შესრულებულია:
    Cleaning
    Feature Engineering
    Feature Selection
    Training
    MLflow logging
model_inference.ipynb — გამოიყენება:
    Model Registry-დან საუკეთესო მოდელის წამოსაღებად
    test set-ზე პროგნოზის გასაკეთებლად
    submission ფაილების გენერაციისთვის
data/ — შეიცავს train.csv და test.csv
submission_XGB_Final.csv — Kaggle-ზე ასატვირთი ფაილი

Feature Engineering
დამატებული feature-ები:
TotalSF — სახლის საერთო ფართობი
TotalBath — აბაზანების ჯამური რაოდენობა 
HouseAge — სახლის ასაკი გაყიდვის დროს
TotalPorchSF — აივნების და ვერანდების ჯამური ფართობი

ეს feature-ები შეიქმნა იმისთვის, რომ უკეთ აისახოს სახლის საერთო ზომა და ზოგადი მდგომარეობა.

კატეგორიული ცვლადების დამუშავება
კატეგორიული ცვლადები გადაყვანილია რიცხვით ფორმატში One-Hot Encoding-ის გამოყენებით (pd.get_dummies).

NaN მნიშვნელობების დამუშავება

გამოყენებული მიდგომები:

"None" — როდესაც მნიშვნელობის არ არსებობა ლოგიკურია
0 — რაოდენობრივი ცვლადებისთვის
Median (group-wise) — LotFrontage-ისთვის (Neighborhood-ის მიხედვით)
Mode — ზოგიერთ კატეგორიულ ცვლადზე

საბოლოოდ ყველა NaN მნიშვნელობა დამუშავდა.

Cleaning
Cleaning ეტაპზე გამოყენებულია ლოგიკაზე დაფუძნებული იმპუტაცია, სადაც თითოეული feature-ის მნიშვნელობა ინდივიდუალურად შეფასდა.

Feature Selection

გამოყენებული მიდგომები:

კორელაციის ანალიზი (SalePrice-თან მიმართებაში)
Heatmap ვიზუალიზაცია
Random Forest feature importance

ამ ეტაპზე მოხდა მნიშვნელოვანი feature-ების იდენტიფიცირება, თუმცა feature-ების რაოდენობა მნიშვნელოვნად არ შემცირებულა.

Training
დატესტილი მოდელები:
    Linear Regression (baseline)
    Random Forest
    Tuned Random Forest (RandomizedSearchCV)
    XGBoost
    Regularized XGBoost

Hyperparameter ოპტიმიზაცია

Random Forest მოდელზე გამოყენებულია RandomizedSearchCV, ხოლო XGBoost-ზე პარამეტრები ხელით დარეგულირდა overfitting-ის შესამცირებლად.

საბოლოო მოდელის შერჩევა

საბოლოოდ არჩეული იქნა Regularized XGBoost, რადგან:

უკეთესად განაზოგადა validation მონაცემებზე
ამცირებს overfitting-ს
აჩვენა საუკეთესო შედეგი Kaggle-ზე

შედეგები :
საბოლოო მოდელმა Kaggle-ზე მიიღო:
RMSE: 0.13688
