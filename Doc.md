# Documentation

SELECT
b.id,
COALESCE(SUM(b.amount), 0) +
COALESCE(SUM(CASE WHEN t.type = 'RECEIVE' THEN t.value ELSE 0 END), 0) -
COALESCE(SUM(CASE WHEN t.type = 'SELL' THEN 1/t.rate * t.value ELSE 0 END), 0) AS amount,
b.currency,
b.dateCreated,
b.lastUpdated
FROM
Balance b
LEFT JOIN
`Transaction` t ON b.id = t.balanceId
GROUP BY
b.currency

*********
SELECT
b.currency AS currency,
COALESCE(SUM(b.amount), 0) +
COALESCE(SUM(CASE WHEN t.type = 'RECEIVE' THEN t.value ELSE 0 END), 0) -
COALESCE(SUM(CASE WHEN t.type = 'SELL' THEN 1/t.rate * t.value ELSE 0 END), 0) AS total_value,
0 AS commission
FROM
Balance b
LEFT JOIN
`Transaction` t ON b.id = t.balanceId
GROUP BY
b.currency

UNION ALL

-- Second part: Get balances for currencies present only in the Transaction table
SELECT
t.currency AS currency,
ABS(
COALESCE(SUM(CASE WHEN t.type = 'RECEIVE' THEN t.value ELSE 0 END), 0) -
COALESCE(SUM(CASE WHEN t.type = 'SELL' THEN 1/t.rate * t.value ELSE 0 END),0)
) AS total_value,
0 AS commission
FROM
`Transaction` t
LEFT JOIN
Balance b ON b.id = t.balanceId
GROUP BY
t.currency;

***

override suspend fun exchange(): Flow<List<Exchange>> {
        return transactionDataSource
            .transaction()
            .combine(
                flowOf(balanceDataSource.balance())
            ) { transactions, balance ->
                // Initialize a map to keep track of final balances for each currency
                val finalBalances = mutableMapOf<String, Double>()
                // Initialize the balance for the single currency
                balance.let {
                    finalBalances[it.currency] =
                        it.amount  // Set initial balance for the single currency
                }
                // Process transactions
                for (transaction in transactions) {
                    when (transaction.type) {
                        Type.SELL -> {
                            val currentAmount =
                                finalBalances.getOrDefault(transaction.currency, 0.0)
                            finalBalances[transaction.currency] = currentAmount - transaction.value
                        }

                        Type.RECEIVE -> {
                            val currentAmount =
                                finalBalances.getOrDefault(transaction.currency, 0.0)
                            finalBalances[transaction.currency] = currentAmount + transaction.value
                        }
                    }
                }

                // Convert the final balances map to a list of Exchange objects
                finalBalances.map { Exchange(it.value, it.key, 0.0) }
            }
    }
