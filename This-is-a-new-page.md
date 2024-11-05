# This method calculate the total value for each converted currency



``override suspend fun exchange(): Flow<List<Exchange>> {``
        ``return transactionDataSource``
            ``.transaction()``
            ``.combine(``
                ``flowOf(balanceDataSource.balance())``
            ``) { transactions, balance ->``
                ``// Initialize a map to keep track of final balances for each currency``
                ``val finalBalances = mutableMapOf<String, Double>()``
                ``// Initialize the balance for the single currency``
                ``balance.let {``
                    ``finalBalances[it.currency] =``
                        ``it.amount  // Set initial balance for the single currency``
                ``}``
                ``// Process transactions``
                ``for (transaction in transactions) {``
                    ``when (transaction.type) {``
                        ``Type.SELL -> {``
                            ``val currentAmount =``
                                ``finalBalances.getOrDefault(transaction.currency, 0.0)``
                            ``finalBalances[transaction.currency] = currentAmount - transaction.value``
                        ``}``

                        ``Type.RECEIVE -> {``
                            ``val currentAmount =``
                                ``finalBalances.getOrDefault(transaction.currency, 0.0)``
                            ``finalBalances[transaction.currency] = currentAmount + transaction.value``
                        ``}``
                    ``}``
                ``}``

                ``// Convert the final balances map to a list of Exchange objects``
                ``finalBalances.map { Exchange(it.value, it.key, 0.0) }``
            ``}``
    ``}``