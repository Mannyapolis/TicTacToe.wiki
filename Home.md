Some code to find out who your enemies are:

	public ArrayList<Integer> getOpponentIDs(int[] boardArray) {
		int i;
		ArrayList<Integer> opponentIDs = new ArrayList<Integer>();
		
		for (i = 0; i < 9; i++) {
			if (boardArray[i] > 0 & boardArray[i] != this.getID()) {
				if(!opponentIDs.contains(new Integer(boardArray[i]))) {
					opponentIDs.add(new Integer(boardArray[i]));
				}
			}
		}
		return opponentIDs;
	}