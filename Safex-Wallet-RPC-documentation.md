# Safex Wallet RPC Documentation
This is list of safex-wallet-rpc calls. Each item has input and output explained, with examples of each. The app safex-wallet-rpc is standalone program. 

All safex-wallet-rpc methods use the same JSON RPC interface. 
<pre><code>IP=127.0.0.1
PORT=18082
METHOD="make_integrated_address"
PARAMS="{\"payment_id\":\"1234567890123456789012345678900012345678901234567890123456789000\"}"
curl \
    -X POST http://$IP:$PORT/json_rpc \
    -d '{"jsonrpc":"2.0","id":"0","method":"'$METHOD'","params":'"$PARAMS"'}' \
    -H 'Content-Type: application/json'
</code></pre>

If the safex-wallet-rp was executed with <code>--rpc-login</code> argument as <code>username:password</code>, then follow this example:

<pre>
<code>
IP=127.0.0.1
PORT=18082
METHOD="make_integrated_address"
PARAMS="{\"payment_id\":\"1234567890123456789012345678900012345678901234567890123456789000\"}"
curl \
    -u username:password --digest \
    -X POST http://$IP:$PORT/json_rpc \
    -d '{"jsonrpc":"2.0","id":"0","method":"'$METHOD'","params":'"$PARAMS"'}' \
    -H 'Content-Type: application/json'
</code></pre>

Note: Safex blockchain has two currency allowed within. Safex Cash (SFX) and Safex Token (SFT). Safex Cash is divisible up to 10 decimal places. Every value is rendered in atomic units. Atomic unit refer to smallest fraction of 1 SFX coin.

NOTE2: Safex Tokens are not divisible but value is still expressed in atomic  units.

This document is updated on 21st December 2018.

Index of JSON RPC Methods:
* <a href="#get_balance"> get_balance </a>
* <a href="#get_address"> get_address </a>
* <a href="#create_address"> create_address </a>
* <a href="#label_address"> label_address </a>
* <a href="#get_accounts"> get_accounts </a>
* <a href="#create_account"> create_account </a>
* <a href="#label_account"> label_account </a>
* <a href="#get_account_tags"> get_account_tags </a>
* <a href="#tag_accounts"> tag_accounts </a>
* <a href="#untag_accounts"> untag_accounts </a>
* <a href="#set_account_tag_description"> set_account_tag_description </a>
* <a href="#get_height"> get_height </a>
* <a href="#transfer"> transfer </a>
* <a href="#transfer_split"> transfer_split </a>
* <a href="#sign_transfer"> sign_transfer </a>
* <a href="#submit_transfer"> submit_transfer </a>
* <a href="#sweep_dust"> sweep_dust </a>
* <a href="#sweep_all"> sweep_all </a>
* <a href="#sweep_single"> sweep_single </a>
* <a href="#relay_tx"> relay_tx </a>
* <a href="#store"> store </a>
* <a href="#get_payments"> get_payments </a>
* <a href="#get_bulk_payments"> get_bulk_payments </a>
* <a href="#incoming_transfers"> incoming_transfers </a>
* <a href="#query_key"> query_key </a>
* <a href="#make_integrated_address"> make_integrated_address </a>
* <a href="#split_integrated_address"> split_integrated_address </a>
* <a href="#stop_wallet"> stop_wallet </a>
* <a href="#rescan_blockchain"> rescan_blockchain </a>
* <a href="#set_tx_notes"> set_tx_notes </a>
* <a href="#get_tx_notes"> get_tx_notes </a>
* <a href="#set_attribute"> set_attribute </a>
* <a href="#get_attribute"> get_attribute </a>
* <a href="#get_tx_key"> get_tx_key </a>
* <a href="#check_tx_key"> check_tx_key </a>
* <a href="#get_tx_proof"> get_tx_proof </a>
* <a href="#check_tx_proof"> check_tx_proof </a>
* <a href="#get_spend_proof"> get_spend_proof </a>
* <a href="#check_spend_proof"> check_spend_proof </a>
* <a href="#get_reserve_proof"> get_reserve_proof </a>
* <a href="#check_reserve_proof"> check_reserve_proof </a>
* <a href="#get_transfers"> get_transfers </a>
* <a href="#get_transfer_by_txid"> get_transfer_by_txid </a>
* <a href="#sign"> sign </a>
* <a href="#verify"> verify </a>
* <a href="#export_outputs"> export_outputs </a>
* <a href="#import_outputs"> import_outputs </a>
* <a href="#export_key_images"> export_key_images </a>
* <a href="#import_key_images"> import_key_images </a>
* <a href="#make_uri"> make_uri </a>
* <a href="#parse_uri"> parse_uri </a>
* <a href="#get_address_book"> get_address_book </a>
* <a href="#add_address_book"> add_address_book </a>
* <a href="#delete_address_book"> delete_address_book </a>
* <a href="#refresh"> refresh </a>
* <a href="#rescan_spent"> rescan_spent </a>
* <a href="#start_mining"> start_mining </a>
* <a href="#stop_mining"> stop_mining </a>
* <a href="#get_languages"> get_languages </a>
* <a href="#create_wallet"> create_wallet </a>
* <a href="#open_wallet"> open_wallet </a>
* <a href="#close_wallet"> close_wallet </a>
* <a href="#change_wallet_password"> change_wallet_password </a>
* <a href="#is_multisig"> is_multisig </a>
* <a href="#prepare_multisig"> prepare_multisig </a>
* <a href="#make_multisig"> make_multisig </a>
* <a href="#export_multisig_info"> export_multisig_info </a>
* <a href="#import_multisig_info"> import_multisig_info </a>
* <a href="#finalize_multisig"> finalize_multisig </a>
* <a href="#sign_multisig"> sign_multisig </a>
* <a href="#submit_multisig"> submit_multisig </a>
* <a href="#get_version"> get_version </a>

<h2 id="get_balance">get_balance </h2>
<p>Return the wallet's balance.</p>

<p>Alias: <em>getbalance</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Return balance for this account.</li>
  <li><em>address_indices</em> - array of unsigned int; (Optional) Return balance detail for those subaddresses.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>balance</em> - unsigned int; The total balance of the current monero-wallet-rpc in session.</li>
  <li><em>unlocked_balance</em> - unsigned int; Unlocked funds are those funds that are sufficiently deep enough in the Monero blockchain to be considered safe to spend.</li>
  <li><em>multisig_import_needed</em> - boolean; True if importing multisig data is needed for returning a correct balance.</li>
  <li><em>per_subaddress</em> - array of subaddress information; Balance information for each subaddress in an account.
    <ul>
      <li><em>address_index</em> - unsigned int; Index of the subaddress in the account.</li>
      <li><em>address</em> - string; Address at this index. Base58 representation of the public keys.</li>
      <li><em>balance</em> - unsigned int; Balance for the subaddress (locked or unlocked).</li>
      <li><em>unlocked_balance</em> - unsigned int; Unlocked balance for the subaddress.</li>
      <li><em>label</em> - string; Label for the subaddress.</li>
      <li><em>num_unspent_outputs</em> - unsigned int; Number of unspent outputs available for the subaddress.</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:18082/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_balance","params":{"account_index":0,"address_indices":[0,1]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "balance": 2149284707144814,
        "multisig_import_needed": false,
        "per_subaddress": [
            {
                "address": "SFXtzTwwyFKDsWb7xu6nUB1UZ8sZJ9rgbCi5VrAt3AN2MaPUAK6Ggwv4WPQBVDKf1BCBVpiyo3hPbW9KntYvTFkhDpf2RyWMFXg",
                "address_index": 0,
                "balance": 2149284707144814,
                "label": "Primary account",
                "num_unspent_outputs": 4383,
                "num_unspent_token_outputs": 1272,
                "token_balance": 304780000000000,
                "unlocked_balance": 2149284707144814,
                "unlocked_token_balance": 304780000000000
            }
        ],
        "token_balance": 304780000000000,
        "unlocked_balance": 2149284707144814,
        "unlocked_token_balance": 304780000000000
    }
}
</code></pre>
</div>

<h2 id="get_address">get_address </h2>
<p>Return the wallet's addresses for an account. Optionally filter for specific set of subaddresses.</p>
<p> NOTE: Subaddresses are currently not supported in Safex blockchain (v2). </p>
<p>Alias: <em>getaddress</em>.</p>

<p>Inputs:</p>

<ul>
  <li><em>account_index</em> - unsigned int; Return subaddresses for this account.</li>
  <li><em>address_index</em> - array of unsigned int; (Optional) List of subaddresses to return from an account.</li>
</ul>

<p>Outputs:</p>

<ul>
  <li><em>address</em> - string; The 95-character hex address string of the monero-wallet-rpc in session.</li>
  <li><em>addresses</em> array of addresses informations
    <ul>
      <li><em>address</em> string; The 95-character hex (sub)address string.</li>
      <li><em>label</em> string; Label of the (sub)address</li>
      <li><em>address_index</em> unsigned int; index of the subaddress</li>
      <li><em>used</em> boolean; states if the (sub)address has already received funds</li>
    </ul>
  </li>
</ul>

<p>Example:</p>

<div><pre><code>$ curl -X POST http://127.0.0.1:18082/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_address","params":{"account_index":0,"address_index":[0,1,4]}}' -H 'Content-Type: application/json'
{
    "id": "0",
    "jsonrpc": "2.0",
    "result": {
        "address": "SFXtzTwwyFKDsWb7xu6nUB1UZ8sZJ9rgbCi5VrAt3AN2MaPUAK6Ggwv4WPQBVDKf1BCBVpiyo3hPbW9KntYvTFkhDpf2RyWMFXg",
        "addresses": [
            {
                "address": "SFXtzTwwyFKDsWb7xu6nUB1UZ8sZJ9rgbCi5VrAt3AN2MaPUAK6Ggwv4WPQBVDKf1BCBVpiyo3hPbW9KntYvTFkhDpf2RyWMFXg",
                "address_index": 0,
                "label": "Primary account",
                "used": true
            },
            {
                "address": "SFXtsyrrJLcHfQf2AGg2BwAVYKFJwJvm2KE3CT9RzY45M1aiaLs52rbMLJMs8hhcJMh8V7auFHVXR6GjcKxf8gSzcHE6oauQq6S31",
                "address_index": 1,
                "label": "",
                "used": false
            },
            {
                "address": "SFXtsyrhUhEUR4dM3o7Pn97nEFiiGNfbcXiekBzMD8Qp7hFcJX2VRjkGPdFmoX9VS8KJ71dasMTiRjbQhYabqKS8dpaYXkmT6BM4T",
                "address_index": 4,
                "label": "",
                "used": false
            }
        ]
    }
}
</code></pre>
</div>

<h2 id="create_address">create_address </h2>
<h2 id="label_address">label_address </h2>
<h2 id="get_accounts">get_accounts </h2>
<h2 id="create_account"> create_account </h2>
<h2 id="label_account"> label_account </h2>
<h2 id="get_account_tags"> get_account_tags </h2>
<h2 id="tag_accounts"> tag_accounts </h2>
<h2 id="untag_accounts"> untag_accounts </h2>
<h2 id="set_account_tag_description"> set_account_tag_description </h2>
<h2 id="get_height"> get_height </h2>
<h2 id="transfer"> transfer </h2>
<h2 id="transfer_split"> transfer_split </h2>
<h2 id="sign_transfer"> sign_transfer </h2>
<h2 id="submit_transfer"> submit_transfer </h2>
<h2 id="sweep_dust"> sweep_dust </h2>
<h2 id="sweep_all"> sweep_all </h2>
<h2 id="sweep_single"> sweep_single </h2>
<h2 id="relay_tx"> relay_tx </h2>
<h2 id="store"> store </h2>
<h2 id="get_payments"> get_payments </h2>
<h2 id="get_bulk_payments"> get_bulk_payments </h2>
<h2 id="incoming_transfers"> incoming_transfers </h2>
<h2 id="query_key"> query_key </h2>
<h2 id="make_integrated_address"> make_integrated_address </h2>
<h2 id="split_integrated_address"> split_integrated_address </h2>
<h2 id="stop_wallet"> stop_wallet </h2>
<h2 id="rescan_blockchain"> rescan_blockchain </h2>
<h2 id="set_tx_notes"> set_tx_notes </h2>
<h2 id="get_tx_notes"> get_tx_notes </h2>
<h2 id="set_attribute"> set_attribute </h2>
<h2 id="get_attribute"> get_attribute </h2>
<h2 id="get_tx_key"> get_tx_key </h2>
<h2 id="check_tx_key"> check_tx_key </h2>
<h2 id="get_tx_proof"> get_tx_proof </h2>
<h2 id="check_tx_proof"> check_tx_proof </h2>
<h2 id="get_spend_proof"> get_spend_proof </h2>
<h2 id="check_spend_proof"> check_spend_proof </h2>
<h2 id="get_reserve_proof"> get_reserve_proof </h2>
<h2 id="check_reserve_proof"> check_reserve_proof </h2>
<h2 id="get_transfers"> get_transfers </h2>
<h2 id="get_transfer_by_txid"> get_transfer_by_txid </h2>
<h2 id="sign"> sign </h2>
<h2 id="verify"> verify </h2>
<h2 id="export_outputs"> export_outputs </h2>
<h2 id="import_outputs"> import_outputs </h2>
<h2 id="import_outputs"> import_outputs </h2>
<h2 id="export_key_images"> export_key_images </h2>
<h2 id="import_key_images"> import_key_images </h2>
<h2 id="make_uri"> make_uri </h2>
<h2 id="parse_uri"> parse_uri </h2>
<h2 id="get_address_book"> get_address_book </h2>
<h2 id="add_address_book"> add_address_book </h2>
<h2 id="delete_address_book"> delete_address_book </h2>
<h2 id="refresh"> refresh </h2>
<h2 id="rescan_spent"> rescan_spent </h2>
<h2 id="start_mining"> start_mining </h2>
<h2 id="stop_mining"> stop_mining </h2>
<h2 id="get_languages"> get_languages </h2>
<h2 id="create_wallet"> create_wallet </h2>
<h2 id="open_wallet"> open_wallet </h2>
<h2 id="close_wallet"> close_wallet </h2>
<h2 id="change_wallet_password"> change_wallet_password </h2>
<h2 id="is_multisig"> is_multisig </h2>
<h2 id="prepare_multisig"> prepare_multisig </h2>
<h2 id="make_multisig"> make_multisig </h2>
<h2 id="export_multisig_info"> export_multisig_info </h2>
<h2 id="import_multisig_info"> import_multisig_info </h2>
<h2 id="finalize_multisig"> finalize_multisig </h2>
<h2 id="sign_multisig"> sign_multisig </h2>
<h2 id="submit_multisig"> submit_multisig </h2>
<h2 id="get_version"> get_version </h2>


