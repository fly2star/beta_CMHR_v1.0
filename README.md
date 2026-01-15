use CLIP framework to cross-modal hashing retrieval

### file
CMHR
├── dataset
│   ├── coco
│   │    └── file.mat
│   ├── flickr
│   │    └── file.mat
│   ├── nuswide
│   │    └── file.mat
│   ├── base.py
│   ├── dataloader.py
│   ├── not-used-id.txt
│   └── used-label.txt
├── model
│   ├── clip.py
│   ├── hash_model.py
│   ├── model.py
│   ├── optimization.py
│   └── simple_tokenizer.py
├── result
│   └── save result
├── train
│   ├── base.py
│   └── hash_train.py
├── utils
│   ├── calc_utils.py
│   ├── get_args.py
│   ├── logger.py
│   ├── utils.py
│   └── codetable.xlsx
└── main.py


main.py (main) ---> hash_train.py (Trainer) ---> 