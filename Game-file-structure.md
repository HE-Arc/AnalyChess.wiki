```gql
type Analysis {
    title: String
    description: String
    result: String
    moves: Move[]
}

type Move {
    comment: String
    arrows: Arrow[]
    move: {
        pgnMove: String
        movements: Movement[]
    }
    moveStrength: MoveStrength
    posEvaluation: PosEvaluation
    tags: Tag[]
}

type Movement {
    sFile: Int
    sRow: Int
    eFile: Int
    eRow: Int
    mPiece: String
}

type Arrow {
    sFile: Int
    sRow: Int
    eFile: Int
    eRow: Int
    color: String
}

enum MoveStrength {
    UNDEFINDED = 0
    GOOD = 1
    MISTAKE = 2
    BRILLANT = 3
    BLUNDER = 4
    INTERESTING = 5
    DUBIOUS = 6
    ONLY_MOVE = 7
    ZUGZWANG = 8
}

enum PosEvaluation {
    UNDEFINDED = 0
    EQUAL = 1
    UNCLEAR = 2
    WHITE_SLIGHTLY_BETTER = 3
    BLACK_SLIGHTLY_BETTER = 4
    WHITE_BETTER = 5
    BLACK_BETTER = 6
    WHITE_WINNING = 7
    BLACK_WINNING = 8
}

enum Tag {
    UNDEFINDED = 0
    NOVELTY = 1
    DEVELOPEMENT = 2
    INITIATIVE = 3
    ATTACK = 4
    COUNTER_PLAY = 5
    TIME_TROUBLE = 6
    WITH_COMPENSATION = 7
    WITH_THE_IDEA = 8
}
```