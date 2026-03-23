# Basehub.test
Base Blockchain test

class Blockchain:
    def __init__(self):
        self.chain = [self.create_genesis_block()]

    def create_genesis_block(self):
        return Block(0, [], "0")

    def add_block(self, transactions):
        previous_block = self.chain[-1]
        new_block = Block(len(self.chain), transactions, previous_block.hash)
        self.chain.append(new_block)

    def is_chain_valid(self):
        for i in range(1, len(self.chain)):
            current = self.chain[i]
            previous = self.chain[i-1]

            # Test 1: Does the stored hash match the actual data?
            if current.hash != current.calculate_hash():
                return False

            # Test 2: Does the block point to the correct previous hash?
            if current.previous_hash != previous.hash:
                return False
        return True
