# railway
# Example in Python (no Node.js needed)
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class TrainRequest(BaseModel):
    train_number: str

@app.post("/mcp/train-status")
def train_status(req: TrainRequest):
    # Replace with real Indian Railways API call
    return {"train": req.train_number, "status": "On Time"}
