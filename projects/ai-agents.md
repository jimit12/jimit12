[← Jimit Mehta](https://github.com/jimit12)

# AI Agents

## Inventory optimization agent

**How much stock should a store reorder when a supplier is running late?**

I built an agent that recommends stock levels for stores, warehouses and distribution centers. It combines sales and inventory records from SAP with supplier delays and warehouse availability.

| Decision | What the agent considers |
| --- | --- |
| When to reorder | How quickly an item sells and how close stock is to its reorder point |
| How much to replenish | Available stock, demand and supplier delays |
| How to review a recommendation | Business rules check the recommendation, and an audit trail records it for the operations team. |

For example, two stores can have the same number of units on the shelf. If one sells through its stock faster, it may need to reorder sooner. The agent considers those differences when it recommends stock levels.

---

[Java Development](https://github.com/jimit12/jimit12/blob/main/projects/java-development.md) · [Machine Learning](https://github.com/jimit12/jimit12/blob/main/projects/machine-learning.md) · [System Design](https://github.com/jimit12/jimit12/blob/main/projects/system-design.md) · [Data Analysis](https://github.com/jimit12/jimit12/blob/main/projects/data-analysis.md)
