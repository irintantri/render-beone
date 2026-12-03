/**
 * Node: GET /api/stats (4da8a4d8-70d8-4935-bd4f-c24f97c51d92)
 * Trigger: Page load
 * Logic: Fetches aggregate counts from DashboardStats.
 */
async function getStats() {
  const stats = await db.DashboardStats.findFirst();
  return stats || { total: 0, inReview: 0, approved: 0 };
}
// Notes covered: on load of the page, GET /api/stats from DashboardStats data table (total, inReview, approved counts).

/**
 * Node: GET /api/protocol?sort_by=&sort_order= (0161768c-00a1-4de1-b2e0-2edf5ad23c1a)
 * Trigger: Frontend Sorting event
 * Logic: Retrieves sorted list from DashboardRow.
 */
async function getProtocols(sortBy, sortOrder) {
  return await db.DashboardRow.findMany({
    orderBy: { [sortBy]: sortOrder }
  });
}
// Notes covered: GET /api/protocol?sort_by=&sort_order= from the DashboardRow data table.

/**
 * Node: on search (d4fe475f-afe4-4601-bef2-f3305e96c104)
 * Trigger: Frontend Search input
 * Logic: Filters DashboardRow by protocol name or ICF name.
 */
async function searchProtocols(protocolName, ICFName) {
  return await db.DashboardRow.findMany({
    where: {
      OR: [
        { name: { contains: protocolName } },
        { icf_name: { contains: ICFName } }
      ]
    }
  });
}
// Notes covered: GET /api/search?protocolName=&ICFName= to search the work queue by name/ID.

/**
 * Node: GET /api/protocol (a4af7d41-fec3-443f-b55e-93d2adc85c0d)
 * Logic: Standard fetch for protocol list.
 * Note: The schema provided in the node description includes a 'files' array 
 * which is not present in the authoritative DashboardRow schema.
 */
async function listProtocols() {
  const rows = await db.DashboardRow.findMany();
  return rows.map(row => ({
    protocolId: row.protocol_id,
    protocolVersion: row.version,
    protocolName: row.name,
    icfName: row.icf_name,
    icfVersion: row.icf_version,
    status: row.status,
    lastModified: row.last_modified,
    files: [] <!-- MISSING_FIELD: DashboardRow.files -->
  }));
}
// Notes covered: Obtain the list of protocols that matches protocolId, version, name, ICF name, ICF version, status and last modification from the database and return the list protocol JSON schema.