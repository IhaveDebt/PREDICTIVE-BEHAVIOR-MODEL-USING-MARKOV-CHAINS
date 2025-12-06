import Foundation

// MARK: - Markov Chain Predictive Model for User Behavior

class MarkovModel {
    private var transitions: [String: [String: Int]] = [:]
    
    func train(sequence: [String]) {
        for i in 0..<sequence.count - 1 {
            let curr = sequence[i]
            let next = sequence[i + 1]
            
            transitions[curr, default: [:]][next, default: 0] += 1
        }
    }
    
    func predict(nextAfter state: String) -> String? {
        guard let options = transitions[state] else { return nil }
        return options.max { a, b in a.value < b.value }?.key
    }
    
    func debug() {
        print("Transition Table:")
        transitions.forEach { state, nexts in
            print("\(state) -> \(nexts)")
        }
    }
}

let model = MarkovModel()
let dataset = ["login", "dashboard", "settings", "dashboard", "logout",
               "login", "dashboard", "profile", "dashboard", "logout"]

model.train(sequence: dataset)
model.debug()

if let prediction = model.predict(nextAfter: "dashboard") {
    print("Predicted next step: \(prediction)")
}
