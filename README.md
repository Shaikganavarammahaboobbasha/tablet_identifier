# Clone the repo and go into it
git clone https://github.com/ruifgmonteiro/pilldex.git
cd pilldex

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate   # On Windows use: venv\Scripts\activate

# Install dependencies
pip install .
pip install -r requirements.txt

# Train the model
cd train
python train.py --dataset dataset --model pilldex.model --labelbin lb.pickle

# (Optional) Check training progress with Tensorboard
tensorboard --logdir=Log/ --port=8101

# Setup the database
cd ../app/database
python create_db.py
python insert_db.py

# Run the Flask application
cd ..
python app.py


http://localhost:5000
